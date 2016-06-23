# Kommunkationskomponenten

## Leistungssteuerungs-Task an die Leistungssteuerung
Der Task spricht die Leistungssteuerung mittels PWM an.
```c
// ...
while (1) {
   if (Mailbox_pend(globalCommInfrastructure.sectorIndexMailbox, &sectorIndex, BIOS_WAIT_FOREVER)) {
      currentPowerValue = sectorPower[sectorIndex];
      if (! Mailbox_post(globalCommInfrastructure.pwmMailbox, &currentPowerValue, BIOS_NO_WAIT)) {
         System_printf("Could not post to pwmMailbox.\n");
         System_flush();
      } else {
         System_printf("Move to .. %d - use %d\n", sectorIndex, currentPowerValue);
         System_flush();
      }
   }
} 
// ...
```
```c
// ...
while (1) {
   if (Mailbox_pend(globalCommInfrastructure.pwmMailbox, &duty, BIOS_WAIT_FOREVER)) {
      System_printf("Use: %d\n", duty);
      System_flush();
      PWM_setDuty(pwmHandle, duty);
   }
}
// ...
```

## Sensorik zum Publisher-Task
Die Sensoren lösen GPIO Interrupts aus, die im Publich-Task verarbeitet werden.
```c
// ...
void isr_1_2_sensor_method(UArg arg0) {
   state = GPIOIntStatus(GPIO_PORTH_BASE, true);
   GPIOIntClear(GPIO_PORTH_BASE, GPIO_INT_PIN_0 | GPIO_INT_PIN_1);

   snprintf(key_string, KEY_MAX_LENGTH, "%c%d", 'H', state);
   if (((hashmap_get(mymap, key_string, (void**) (&value)) == 0) && possibleDebounce())) {
      setTickVariables();
      System_printf("Finished Sektor %d\n", value->number);
      postSectorIndexEvent(&(value->number));
      postSectorDataEvent(value->number, (uint32_t) 0, (uint32_t) 0);
   }
}
// ...
```

## Receiver-Task zu Leistungssteuerungs-Task
Der Task schaltet das spezifische Array auf das mit den neuen Werten um

## Publisher-Task zu Brain
Die Daten werden im Publisher-Task gesammelt und beim Auslösen des des letzten Sensors mittles UDP an das Brain weitergegeben. 
```c
// ...
if (currentTrackData.id == MAX_SECTORS) {
   bytesSent = sendto(udpSocket, startOfBuffer, 32, 0, (struct sockaddr *)&targetAddress, sizeof(targetAddress));
   if (bytesSent <= 0) {
      System_printf("Failed to send track via UDP broadcast.\n");
   }
   else {
      System_printf("Sent %d bytes via UDP.\n", bytesSent);
   }
   System_flush();

   // reset
   sendBuffer = startOfBuffer;
}
// ...
```

## Brain zu Receiver-Task
Der Receiver-Task empfängt UDP Pakete vom Brain und schickt die Daten an den Track-Supervisor weiter.

## Taster zu Brain
Taster 1 löst bei drücken einen POST /reset Request mittels HTTP an das Brain aus. Taster 2 schiebt die Daten, die der Sensorik-Verteilungs-Task aggregiert hat, via POST /data, ans Brain weiter.

### Update 23.06.2016
Die Taster-Funktion wurde aus Zeitmangel nicht umgesetzt.

## Update vom 20.05.2016
![Kommunikation und Architektur](http://s32.postimg.org/e7g96ki4j/ese_archi_page_001.jpg)

Das obige Bild zeigt die Architektur und dazugehörig die verwendeten Kommunikationsmodelle. Eine kurze Beschreibung zu den Prozessen folgt hier:
* Ein klassischer GPIO Interrupt wird bei dem Durchbrechen von Sensoren ausgelöst. Dieser löst wiederum ein "Posten" in die SectorIndexMailbox aus. Erreich der letzte Sektor die Mailbox, wird die erweiterte Information (siehe Brain) per UDP an das Brain weitergeleitet
* Der Receiver schaltet bei erhalt von einer neuen Rundeinformation auf diese um und gibt den Speicher für die alte Runde frei. Diese Information zieht dann automatisch beim nächsten Switch vom Track-Supervisor.
* Dieser Sektor-Wert wird vom Track-Supervisor in die PWM-Mailbox "gepostet".
* Der PWM-Controller-Task horch auf die PWM-Mailbox und korrigiert bei einem neuen Wert die Steuerung auf eben diesen
* Das Brain für Berechnung durch und entscheidet zu einem bestimmten Zeitpunkt neue Werte an den Track-Supervisor zu übertragen. Hierzu wird in eine SectorIndexPowerQueue gepostet.
* Auf diese SectorIndexPowerQueue pendet der Track-Supervisor. Bei Information wird die Information zu den Power-Werten upgedatet.