##Wir beginnen mit einfachen Zielen (grobes Konzept)

1. __Steuerung des Autos über PWM__:
  Der Trafo liefert 14,4V, über PWM soll es möglich sein, das Auto mit Leistungswerten zwischen 0 und 100% zu versorgen.   
  Diese Werte werden über eine Mailbox (?) bereitgestellt. Initial fährt das Auto mit 75% Leistung.

2. __Sensorik__:
  Im ersten Schritt wird z.B. über einen Mikroschalter (https://de.wikipedia.org/wiki/Mikroschalter) Beginn/Ende einer Runde festgestellt. Die Rundenzeit wird durch Differenzbildung von zwei Timestamps berechnet und ausgegeben.

3. __Kommunikation ausgehend__:
  Über einen geeigneten Kanal (UDP) werden die Timestamps der "Sensorauslösung" publiziert.

4. __Kommunikation eingehend (TCP oder UDP)__:
  Die Leistungswerte für die nächste Runde werden empfangen und an den PWM Controller übergeben.
