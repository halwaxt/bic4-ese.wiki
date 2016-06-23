Siehe Meilenstein-Liste für die zeitliche Komponente

# Basis
1. __Steuerung des Autos über PWM__:
  Der Trafo liefert 14,4V, über PWM soll es möglich sein, das Auto mit Leistungswerten zwischen 0 und 100% zu versorgen.   
  Diese Werte werden über eine Mailbox (oder Queue) bereitgestellt. Initial fährt das Auto mit 75% Leistung.

2. __Sensorik__:
  Im ersten Schritt wird z.B. über einen Mikroschalter (https://de.wikipedia.org/wiki/Mikroschalter) Beginn/Ende einer Runde festgestellt. Die Rundenzeit wird durch Differenzbildung von zwei Timestamps berechnet und ausgegeben.

3. __Kommunikation ausgehend - Sensorik__:
  Über einen geeigneten Kanal (UDP) werden die Timestamps der "Sensorauslösung" publiziert.

4. __Kommunikation eingehend (TCP oder UDP) - Brain__:
  Die Leistungswerte für die nächste Runde werden empfangen und an den PWM Controller übergeben.

## Ergebnis
Steuerung des Autos und Sensorik funktionieren. Restliche Dinge noch nicht ganz, daher auf nächsten Milestone verschoben

# Kommunikation der Komponenten
Die in "Basis" definierten Komponente müssen miteinander interagieren können. Die Daten müssen einmal den Flow durch die komplette Komponenten-Liste schaffen. Hierbei ist der Inhalt der Daten nebensächlich - wesentlich ist die Kommunikation von:
- Board zu Steuerung
- Sensorik zu Board
- Sensorik zu Brain
- Brain zu Board

## Ergebnis
Die Kommunikation innerhalb des Boards funktioniert, es konnte aber noch keine Zeit in die UDP Broadcasts vom und zum Board investiert werden - daher auf nächsten Milestone verschoben.

# Optimierung der Komponente
1. __Steuerung des Autos über PWM__:
  Die Steuerung soll sehr zeitnah und "fine-grained" definiert werden können. Es muss möglich sein, mit sekündlich definierten Daten die Steuerung d. Autos anzupassen. Außerdem muss die Steuerung auf "Prozent"-genau weitergegeben werden können.

2. __Sensorik__:
  Es sollen beliebig viele Sensoren angebracht werden können. Die Daten werden gesammelt und nach dem definierten (konfigurierten, letzten) Sensor wird das Ende der Runde erkannt. Es soll auch möglich sein, per "Stop" einen "Ausfall" des Autos zu signalieren - die Daten der restlichen Sensoren müssen dahingehend weitergeschickt werden (zB als "invalid" markiert).
Außerdem soll es möglich sein, die Daten per sofort an die Steuerung weiterzugeben, um definierte Punkte zu bestimmen, an denen die Steuerung zum nächsten Datensatz wechseln kann.

3. __Kommunikation ausgehend - Sensorik__:
  Keine weitere Funktion notwendig

4. __Kommunikation eingehend - Brain (TCP oder UDP)__:
  Zusätzlich zum Umwandeln und Weiterleiten der Daten an die Steuerung ist auch ein Optimierungsprozess umzubauen, der die Daten, gemeinsam mit historischen Daten, in Beziehung setzt und damit neue Daten für die Steuerung definiert. Ein optimaler Algorithmus ist noch nicht notwendig, es soll aber zumindest mit den persistenten Daten von vorhergehenden Runden kombiniert werden.

## Ergebnis
Alles umgesetzt, auch die Kommunikation vom Board weg. Kommunikation zum Board wird im letzten Milestone inkludiert

# Finale Verbesserungen

1. __Steuerung des Autos über PWM__:
  Keine weitere Funktion notwendig
2. __Sensorik__:
  Keine weitere Funktion notwendig
3. __Kommunikation ausgehend - Sensorik__:
  Keine weitere Funktion notwendig
4. __Kommunikation eingehend - Brain (TCP oder UDP)__:
Der lernende Algorithmus ist weiter zu verbessern. Es soll zwischen zwei Modi gewählt werden können: Beim _aggressiven_ Modus wählt das Board zur Steuerung immer die maximal mögliche Geschwindigkeit. D.h. in der ersten Runde wird bis zu einem Ausfall mit 100% gewahren. Es wird dann im nächsten Versuch an einer definierten Stelle "heruntergeschalten" - und zwar Schrittweise, bis der zuvor nicht geschaffte Sektor geschafft wird. Beim _defensiven_ Modus wird zB mit 50% gestartet und in weiterer Folge schrittweise, bis zu einem Ausfall, verbessert. Der höchste, erfolgreiche Versuch wird pro Sektor gespeichert. Im nächsten Schritt, werden die Abhängigkeiten zwischen den Sektoren miteinberechnet - da zB, wenn bei Sektor C die Geschwindigkeit von 70% möglich ist, Sektor D dann aber zum erfolgreichen passieren nur mit 30% gefahren werden kann  (=Durchschnitt 50%) muss versucht werden, ob auch zB 60% und 45% möglich sind (=Durchschnitt ~53%).

## Ergebnis
Alles umgesetzt, außer der "lernende" Algorithmus (aus Zeitmangel). Daher: Alternative mit Benutzer-Interaktion. Benutzer kann mittels einfacher GUI Werte für die Sektoren hinterlegen und diese ans Board sehen. Das Auto fährt dann die vorgegeben Power Values "ab", bis neue eingegeben werden.