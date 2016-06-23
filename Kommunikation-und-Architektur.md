# Kommunkationskomponenten

## Leistungssteuerungs-Task an die Leistungssteuerung
Der Task spricht die Leistungssteuerung mittels PWM an.

## Sensorik zum Publisher-Task
Die Sensoren lösen GPIO Interrupts aus, die im Publich-Task verarbeitet werden.

## Receiver-Task zu Leistungssteuerungs-Task
Der Task schreibt in eine Mailbox, auf die der Leistungssteurungs-Task hört.

## Publisher-Task zu Brain
Die Daten werden im Publisher-Task gesammelt und beim Auslösen des des letzten Sensors mittles UDP an das Brain weitergegeben. 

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

# Code-Passagen
Der hier ersichtliche Code beschreibt die Prozesse nur grob und ist in seiner Einheit nicht vollständig und daher auch nicht ausführbar.

## Leistungssteuerungs-Task an die Leistungssteuerung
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