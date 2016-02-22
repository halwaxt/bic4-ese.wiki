# Idee
Das "Brain" hat die Aufgabe, die Daten, die via UDP vom "Sensor Reader" geschickt wurden, in Empfang zu nehmen und mit hochaufwendig, hochtechnischen und hoch-heuristischen Algorithmen ;-) - in Zusammenspiel mit den persistierten Daten - diese in eine neue, "bessere" Runde (in neue, "bessere" Sektoren) einfließend zu lassen. Danach werden die Daten via TCP (oder UDP?) an den "Empfänger"-Endpoint weitergeleitet, der die Daten in eine zB Mailbox gibt - die später vom PWM Controller für zukünftige Runden abgerufen wird.

# Basisfunktionalität
Als Minimum muss das "Brain" dazu fähig sein, Daten von einer externen Quelle (zB einem UART Task), zu lesen und auf Basis dieser Daten für den "Empfänger"-Endpoint vorzubereiten. Diese werden dann an eine anderen externe Quelle (zB einem UART Task) weitergeleitet. Eine Erweiterung der Basisfunktionalität wäre bereits eine Ausgangskommunikation mittels TCP (UDP) und eine Eingangskommunikation mittles UDP.

# Erweiterte Funktionalität
In weiterer Folge wird der Algorithmus des "Brains" erweitert. Die eingehenden Daten werden zusammen mit den persistierten Daten der letzten Runden in Kontext gesetzt und es wird ein neuer "Rundenvorschlag" ausgearbeitet, der die Rundenzeit verbessern soll. Diese Daten werden, wie schon oben, an den "Empfänger"-Endpoint weitergeleitet.