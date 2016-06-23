# Idee
Im ersten Schritt werden die Werte der Sensoren (rein mechanisch, [magentisch](https://www.conrad.at/de/reed-kontakt-1-schliesser-200-vdc-140-vac-1-a-10-w-pic-ms-328-3-503533.html) oder [licht-basierend](http://physicalcomputing.at/epages/f46ab952-295a-4f65-8ffa-38a4b8eec267.sf/de_DE/?ObjectPath=/Shops/f46ab952-295a-4f65-8ffa-38a4b8eec267/Products/A-10722)) vom "Sensor Reader" gepollt. Gleichzeitig versorgt der Sensor Reader (oder der Sensor selber?) den PWM Controller mit der Information, welche Schranke soeben durchbrochen wurde (auf Basis dieser Information "switcht" der PWM Controller zu den richtigen Sektoren-Daten).
Die Sensor-Daten werden im "Sensor Reader" gehalten und mit den Timestamps angereichert ("Start" = "End" vom letzten Sensor, "End" = Zeitpunkt d. Interrupts d. Sensors). Nach dem Drücken des "Start" Buttons werden die Daten mit der aktuellen Runden-Information angereichert und an das Brain weitergeleitet.

## Basisfunktionalität
Als Minimum ist es notwendig dass der "Sensor Reader" die Daten vom Interrupt des Sensors pollt. Der Interrupt wird gleichzeitig an den PWM Controller weitergegeben. Danach erfolgt via UDP eine Weiterleitung der Rundenzeit (siehe oben) an das Brain. Im ersten Schritt reicht es auch, den Sensoren-Werte an zB einen UART Task weiterzugeben.

### Ergebnis
Wurde umgesetzt.

## Erweiterte Funktionalität
Bei erfolgreicher Umsetzung der Basisfunktionalität ist es wünschenswert mehrere Sensoren auf der Bahn anzubringen, um die den PWM Controller differenzierter ansteuern zu können. In diesem Fall wird auf den Interrupt genauso "gehorcht", aber es werden die Sensoren-Werte gehalten, bis via GPIO Button ein "Start" signalisiert wird - oder der zuvor markierte, letzte Sektor erreicht wurde. Danach werden die Sensoren-Werte wie beschrieben angereichert und in Array-Form ans Brain weitergegeben. Auch hier ist ein UART Task, der die Werte in Empfang nimmt, kein Nachteil.

### Ergebnis
Keine Einbeziehung der GPIO Buttons.

# Umsetzung
Hier wird die Umsetzung, die darin entstandenen Probleme und etwaige Adaptierungen an der eigentlichen Idee (siehe oben) erörtert

## Probleme mit mechanischem Schalter und Umstieg auf Infrarot-Lösung
Eingangs wurde ein mechanischer Schalter getestet und die Schaltung dafür gebaut - allerdings erwies sich das nach einigen Stunden an Aufwand als sehr aufwändig und undurchsichtig. Daher wurde in weiterer Folge ein Versuch mit einer [Infrarot-Schranke](http://www.pollin.de/shop/dt/NzA0OTc4OTk-/Bauelemente_Bauteile/Aktive_Bauelemente/Optoelektronik/Infrarot_Lichtschranken_Paare_TEMIC_K153P.html
) gestartet.
Hierbei wurde der Emitter (Sender) mit Strom versorgt und ein 84 Ohm Widerstand dafür angebracht. Der Detector (Empfänger) wurde mit einem 10k Ohm Widerstand ausgestattet und ebenso mit Strom versorgt.
Es wurde vorerst ein einfaches Standard-Projekt hergenommen und lediglich ein LED (PF4) sowie ein GPIO-PIN (PF1) - WPD - aktiviert und konfiguriert. Alle 0,1 Sekunden wird der Wert vom PIN gelesen und falls das Infrarot-Signal ankommt das LED zum Leuchten gebracht - andernfalls bleibt es aus.
In [diesem](https://www.youtube.com/watch?v=9JGBLO2d8rU) Video ist die erfolgreiche Umsetzung demonstriert.

## Weitere Vorgehensweise
Die Infrarot-Lösung genügt aller Voraussicht nach den Ansprüchen des Projekts, daher wird in nächster Phase die Umsetzung der Verwendung in einen Task übersetzt und dort getestet. War dies erfolgreich, wird eine zweite Infrarot-Sender und -Empfänger Kombination am Board angebracht und ein erster Versuch unternommen, einen "Sektor" zu implementieren.
Des weiteren sollte eine Möglichkeit gefunden werden, die Daten nicht nur vom GPIO-Port zu Pollen - sondern ggf. einen Interrupt zu verwenden.

## Update 04.04.2016
Ab sofort sind zwei Sensor-Paare in Verwendung, die mittles GPIO Interrupt LEDs zum Leuchten bringen. Diese werden bereits in Tasks abgehandelt und schreiben Daten in eine Queue - die vom UART ausgelesen wird. Noch zu machen ist eine Kalkulation der Dauer für einen Sektor.

## Update 20.05.2016
Es ist nun genügend "Hardware" vorhanden und bis zu 6 Sensoren auf der Bahn zu platzieren. Der Code wurde dahingehend optimiert dass kein "Prellen" der Sensoren mehr möglich ist. Der Interrupt ist auf Falling Edge eingestellt. Auch auf dem Board wurden die notwendigen Port umkonfiguriert und reserviert:
Sensor1: PortH - Pin0
Sensor2: PortH - Pin1
Sensor3: PortK - Pin4
Sensor4: PortK - Pin5
Sensor5: PortK - Pin6
Sensor6: PortK - Pin7
Sobald einer der Interrupts auslöst, wird die korrespondierende Sektor-ID in die sectorIndexMailbox geschickt. Die Leistungssteuerung horcht auf diese Mailbox und schaltet, sobald ein Interrupt ausgelöst wurde, zum dazugehörigen Index in der aktuell verfügbaren Steuerungsdefinition (Ein Array, welches für jeden Sektor einen bestimmten Wert hinterlegt hat der dafür verwendet wird, um die Leistungssteuerung dahingehend anzupassen).
Zusätzlich zu obiger Mailbox muss noch eine weitere Information weitergetragen werden: Es ist notwendig jeden Sektorzeit mittels HTTP (so der aktuelle Plan) an das "Brain" zu übertragen. Es werden also keine kompletten Runden(-zeiten), sondern jeweils die Information für den zuletzt ausgelösten Interrupt übertragen. Dass hat den Vorteil, dass bei einem fehlerhaften Interrupt trotzdem der darauffolgende auslöst und die Information weiterschickt. Das Brain hat anschließend die Möglichkeit zu entscheiden was mit dieser Information passiert.
Mittels Clock-Task wird sichergestellt dass eine genaue Feststellung der eigentlichen Sektorzeit möglich ist. Der Clocktask löst alle 1/100sec aus und zählt eine Variable hoch, die anschließend im ms-Bereich die Sektorzeit definiert.
Um das eigentliche "Timestamping" kümmert sich anschließend aus Performance- und Einfachheitsgründen das Brain.

# Code-Passagen
Der hier ersichtliche Code beschreibt die Prozesse nur grob und ist in seiner Einheit nicht vollständig und daher auch nicht ausführbar.

## Set-Up
```c
// ...
void initialize_IR() {
   /// GPIOPinTypeGPIOInput(GPIO_PORTF_BASE, GPIO_PIN_1);
   // GPIOPinTypeGPIOInput(GPIO_PORTF_BASE, GPIO_PIN_2);
   GPIOPadConfigSet(GPIO_PORTF_BASE, GPIO_PIN_1, GPIO_STRENGTH_2MA, GPIO_PIN_TYPE_STD_WPD);
   GPIOPadConfigSet(GPIO_PORTF_BASE, GPIO_PIN_2, GPIO_STRENGTH_2MA, GPIO_PIN_TYPE_STD_WPD);
   GPIOPadConfigSet(GPIO_PORTH_BASE, GPIO_PIN_0, GPIO_STRENGTH_2MA, GPIO_PIN_TYPE_STD_WPD); // SEKTOR 1
   GPIOPadConfigSet(GPIO_PORTH_BASE, GPIO_PIN_1, GPIO_STRENGTH_2MA, GPIO_PIN_TYPE_STD_WPD); // SEKTOR 2
   GPIOPadConfigSet(GPIO_PORTK_BASE, GPIO_PIN_4, GPIO_STRENGTH_2MA, GPIO_PIN_TYPE_STD_WPD); // SEKTOR 3
   GPIOPadConfigSet(GPIO_PORTK_BASE, GPIO_PIN_5, GPIO_STRENGTH_2MA, GPIO_PIN_TYPE_STD_WPD); // SEKTOR 4
   GPIOPadConfigSet(GPIO_PORTK_BASE, GPIO_PIN_6, GPIO_STRENGTH_2MA, GPIO_PIN_TYPE_STD_WPD); // SEKTOR 5
   GPIOPadConfigSet(GPIO_PORTK_BASE, GPIO_PIN_7, GPIO_STRENGTH_2MA, GPIO_PIN_TYPE_STD_WPD); // SEKTOR 6
}

// ...
```

## Interrupts
```c
// ...
void isr_3_6_sensor_method(UArg arg0) {
   state = GPIOIntStatus(GPIO_PORTK_BASE, true);
   GPIOIntClear(GPIO_PORTK_BASE,
   GPIO_INT_PIN_4 | GPIO_INT_PIN_5 | GPIO_INT_PIN_6 | GPIO_INT_PIN_7);

   snprintf(key_string, KEY_MAX_LENGTH, "%c%d", 'K', state);
   if ((hashmap_get(mymap, key_string, (void**) (&value)) == 0) && possibleDebounce()) {
      setTickVariables();
      System_printf("Finished Sektor %d\n", value->number);
      postSectorIndexEvent(&(value->number));
      postSectorDataEvent(value->number, (uint32_t) 0, (uint32_t) 0);
   }
}
// ...
```

