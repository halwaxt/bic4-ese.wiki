Siehe Meilenstein-Liste für die zeitliche Komponente

# Basis
1. __Steuerung des Autos über PWM__:
  Der Trafo liefert 14,4V, über PWM soll es möglich sein, das Auto mit Leistungswerten zwischen 0 und 100% zu versorgen.   
  Diese Werte werden über eine Mailbox (?) bereitgestellt. Initial fährt das Auto mit 75% Leistung.

2. __Sensorik__:
  Im ersten Schritt wird z.B. über einen Mikroschalter (https://de.wikipedia.org/wiki/Mikroschalter) Beginn/Ende einer Runde festgestellt. Die Rundenzeit wird durch Differenzbildung von zwei Timestamps berechnet und ausgegeben.

3. __Kommunikation ausgehend__:
  Über einen geeigneten Kanal (UDP) werden die Timestamps der "Sensorauslösung" publiziert.

4. __Kommunikation eingehend (TCP oder UDP)__:
  Die Leistungswerte für die nächste Runde werden empfangen und an den PWM Controller übergeben.

# Kommunikation der Komponenten
Die in "Basis" definierten Komponente müssen miteinander interagieren können. Die Daten müssen einmal den Flow durch die komplette Komponenten-Liste schaffen. Hierbei ist der Inhalt der Daten nebensächlich - wesentlich ist die Kommunikation von:
- Board zu Steuerung
- Sensorik zu Board
- Sensorik zu Brain
- Brain zu Board

# Optimierung der Komponente
1. __Steuerung des Autos über PWM__:
  Die Steuerung soll sehr zeitnah und "fine-grained" definiert werden können. Es muss möglich sein, mit zB sekündlich definierten Daten die Steuerung d. Autos anzupassen.

2. __Sensorik__:
  Es sollen beliebig viele Sensoren angebracht werden können. Die Daten werden gesammelt und nach dem definierten (konfigurierten Sensor) wird das Ende der Runde erkannt. Es soll auch möglich sein, per "Stop" einen "Ausfall" des Autos zu signalieren - die Daten der restlichen Sensoren müssen dahingehend weitergeschickt werden (als "invalid" markiert).
Außerdem soll es möglich sein, die Daten per sofort an die Steuerung weiterzugeben, um definierte Punkte zu bestimmen, an denen die Steuerung zum nächsten Datensatz wechseln kann.

3. __Kommunikation ausgehend__:
  Keine weitere Funktion notwendig

4. __Kommunikation eingehend (TCP oder UDP)__:
  Zusätzlich zum Umwandeln und Weiterleiten der Daten an die Steuerung ist auch ein Optimierungsprozess umzubauen, der die Daten, gemeinsam mit historischen Daten, in Beziehung setzt und damit neue Daten für die Steuerung definiert.

# Optimierung der Interaktion
