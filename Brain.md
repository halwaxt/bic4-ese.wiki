# Idee
Das "Brain" hat die Aufgabe, die Daten, die via UDP vom "Sensor Reader" geschickt wurden, in Empfang zu nehmen und mit hochaufwendig, hochtechnischen und hoch-heuristischen Algorithmen ;-) - in Zusammenspiel mit den persistierten Daten - diese in eine neue, "bessere" Runde (in neue, "bessere" Sektoren) einfließend zu lassen. Danach werden die Daten via TCP (oder UDP?) an den "Empfänger"-Endpoint weitergeleitet, der die Daten in eine zB Mailbox gibt - die später vom PWM Controller für zukünftige Runden abgerufen wird.

# Basisfunktionalität
Als Minimum muss das "Brain" dazu fähig sein, Daten von einer externen Quelle (zB einem UART Task), zu lesen und auf Basis dieser Daten für den "Empfänger"-Endpoint vorzubereiten (im einfachsten Fall wird die "Power" bei erfolgreichem Durchlauf erhöht, bei nicht erfolgreichem verringert). Diese werden dann an eine anderen externe Quelle (zB einem UART Task) weitergeleitet. Eine Erweiterung der Basisfunktionalität wäre bereits eine Ausgangskommunikation mittels TCP (UDP) und eine Eingangskommunikation mittles UDP.

# Erweiterte Funktionalität
In weiterer Folge wird der Algorithmus des "Brains" erweitert. Die eingehenden Daten werden zusammen mit den persistierten Daten der letzten Runden in Kontext gesetzt und es wird ein neuer "Rundenvorschlag" ausgearbeitet, der die Rundenzeit verbessern soll. Diese Daten werden, wie schon oben, an den "Empfänger"-Endpoint weitergeleitet.
Es sollen zwei Modi verfügbar sein - aggressiv und defensiv (siehe [Meilensteine)](https://github.com/halwaxt/bic4-ese/wiki/Meilensteine---Detaillierte-Beschreibung)).

# Perfektionierte Funktionalität
Wenn es möglich ist, die Daten von vorherigen erfolgreichen und nicht-erfolgreichen Sektorzeiten in den nächsten "Versuch" einzurechen ist darauf aufbauend die Abhängigkeit von Sektoren zu beachten. Wie in der [Meilensteine)](https://github.com/halwaxt/bic4-ese/wiki/Meilensteine---Detaillierte-Beschreibung) schon kurz angeschnitten ist es möglich, dass Sektor C mit einer Maximal-Leistung von 70% passierbar ist, darauf aufbauend Sektor D allerdings mit maximal 30% passiert werden kann (=Durchschnitt 50% - bei selber Länge). Falls es aber möglich ist, zB Sektor C nur mit 60% zu passieren - dafür aber Sektor D mit 45% möglich ist (=Durchschnitt ~53%) wäre dieser der bessere Ansatz. Hierbei muss auch auf die "erwartete" und gegeben Länge der Sektoren (und der Sektorkombination) geachtet werden. Obiger Ansatz ist zB nicht besser, wenn Sektor C doppelt so lang wie Sektor D ist (erster Ansatz: 1*70 + 0,5*30 = ~43% - zweiter Ansatz: 1*60 + 0,5*45 = ~42%)

## Update 20.05.2016
Bisher konnte aus Zeitgründen noch keine Zeit in das eigentliche Brain investiert werden. Wie bereits erwähnt wird auch hier nur eine abgespeckte Version möglich sein - da der eigentliche Plan mit 3 Projektmitgliedern festgesetzt war.
Zumindest umzusetzen ist folgendes: Es muss eine HTTP-Schnittstelle zur Verfügung stehen, die von der Sensorik bei jedem Interrupt mit Daten (der aktuellen Zeit für den letzten Sektor) befüllt werden kann. Das "Brain" legt diese Daten dann in einen (möglicherweise) nicht-flüchtigen Speicher ab. Zusätzlich werden beim Starten des "Brains" einige vordefinierte Runden (mit genauen Sektorgeschwindigkeiten) hinterlegt, die im ersten Schritt periodisch vom "Brain" an die Leistungssteuerung übertragen werden können.
Wenn Zeit bleibt ist hier natürlich ein anderer Ansatz das Ziel: Die Informationen, die das "Brain" von der Sensorik erhält sollte persistent abgelegt werden und es sollte zB einen Hintergrundprozess geben, der laufend historische und aktuelle Informationen über Sektoren, Zeiten und Geschwindigkeiten in Verhältnis setzt und daraus eine mögliche besser (bzw. optimale) Geschwindigkeit für einen Sektor errechnet (und damit die Zeit für den Sektor - und letztlich für die ganze Runde optimiert).
Die Information die von der Sensorik an das Brain übergeben wird muss folgende Informationen beinhalten:
* eindeutige ID des Sensors (bzw. Sektors) der gerade ausgelöst hat
* die lt. Clock-Task erreichnete Zeit seit dem auslösen des davorliegenden Sensor
* den für diesen Sektor von der Leistungssteuerung verwendeten Power-Wert
* eindeutige ID der Liste aller Power-Werte die zu obigem Power-Wert gehören

Anhand dieser vier Werte kann das "Brain" folgende Informationen ableiten:
* Wie lange hat es gedauert, bis der zu ID des Sensors gehörige Sektor abgeschlossen wurde
* Mit welcher Geschwindigkeit wurde dieser Sektor durchfahren und dank der ID zur Liste der Power-Werte auch: welche Geschwindigkeit war (potentiell) die Eintrittsgeschwindigkeit in den Sektor (durch jene Informationen die vom vorherigen Sektor bereits erhalten wurden)
* Es hat ein Sektor fälschlicherweise nicht ausgelöst (zB an Sensor 1 folgt - statt Sensor 2 - Sensor 3) - diese Information kann zB in der DB hinterlegt werden

Diese Informationen sind anschließend die Basis für die Weiterverarbeitung und Berechnung der nächsten, zu versuchenden, Power-Werte.