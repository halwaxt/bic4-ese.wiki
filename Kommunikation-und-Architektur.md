## Leistungssteuerungs-Task an die Leistungssteuerung
Der Task spricht die Leistungssteuerung mittels PWM an.

## Sensorik zum Sensorik-Verteilungs-Task
Die Sensoren lösen GPIO Interrupts aus, die im Sensorik-Verteilungs-Task verarbeitet werden.

## Sensorik-Verteilungs-Task zu Leistungssteuerungs-Task
Der Task löst einen Interrupt aus, auf den der Leistungssteurungs-Task hört.

## Sensorik-Verteilungs-Task zu Brain
Die Daten werden im Sensorik-Verteilungs-Task gesammelt und beim Auslösen des GPIO Interrupts des Tasters am Board mittles HTTP an das Brain weitergegeben. Die Response wird in eine Queue gelegt.

## Brain zu Leistungssteuerungs-Task
Der Leistungssteuerungs-Task horcht auf obige Queue und passt auf dieser Basis die Leistungssteuerung an.

## Taster zu Brain
Taster 1 löst bei drücken einen POST /reset Request mittels HTTP an das Brain aus. Taster 2 schiebt die Daten, die der Sensorik-Verteilungs-Task aggregiert hat, via POST /data, ans Brain weiter.

## Update vom 20.05.2016
![Kommunikation und Architektur](http://s32.postimg.org/e7g96ki4j/ese_archi_page_001.jpg)
