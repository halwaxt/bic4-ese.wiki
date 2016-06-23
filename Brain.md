# Idee
Das "Brain" hat die Aufgabe, die Daten, die via UDP Broadcast vom "Sensor Reader" geschickt wurden, in Empfang zu nehmen und mit hochaufwendig, hochtechnischen und hoch-heuristischen Algorithmen ;-) - in Zusammenspiel mit den persistierten Daten - diese in eine neue, "bessere" Runde (in neue, "bessere" Sektoren) einfließend zu lassen. Danach werden die Daten via UDP Broadcast an den "Empfänger"-Endpoint weitergeleitet, der die Daten in eine Mailbox gibt - die später vom Track-Supervisor für zukünftige Runden abgerufen wird.

# Basisfunktionalität
Als Minimum muss das "Brain" dazu fähig sein, Daten von einer externen Quelle (zB einem UART Task), zu empfangen und auf Basis dieser Daten für den "Empfänger"-Endpoint vorzubereiten (im einfachsten Fall wird die "Power" bei erfolgreichem Durchlauf erhöht, bei nicht erfolgreichem verringert). Diese werden dann an eine anderen externe Quelle (zB einem UART Task) weitergeleitet. Eine Erweiterung der Basisfunktionalität wäre bereits eine Ausgangskommunikation mittels UDP und eine Eingangskommunikation mittles UDP.
## Ergebnis
Die Basisfunktionalität wurde wie beschrieben umgesetzt

# Erweiterte Funktionalität
In weiterer Folge wird der Algorithmus des "Brains" erweitert. Die eingehenden Daten werden zusammen mit den persistierten Daten der letzten Runden in Kontext gesetzt und es wird ein neuer "Rundenvorschlag" ausgearbeitet, der die Rundenzeit verbessern soll. Diese Daten werden, wie schon oben, an den "Empfänger"-Endpoint weitergeleitet.
Es sollen zwei Modi verfügbar sein - aggressiv und defensiv (siehe [Meilensteine)](https://github.com/halwaxt/bic4-ese/wiki/Meilensteine---Detaillierte-Beschreibung)).
## Ergebnis
Siehe Endergebnis unten

# Perfektionierte Funktionalität
Wenn es möglich ist, die Daten von vorherigen erfolgreichen und nicht-erfolgreichen Sektorzeiten in den nächsten "Versuch" einzurechen ist darauf aufbauend die Abhängigkeit von Sektoren zu beachten. Wie in der [Meilensteine)](https://github.com/halwaxt/bic4-ese/wiki/Meilensteine---Detaillierte-Beschreibung) schon kurz angeschnitten ist es möglich, dass Sektor C mit einer Maximal-Leistung von 70% passierbar ist, darauf aufbauend Sektor D allerdings mit maximal 30% passiert werden kann (=Durchschnitt 50% - bei selber Länge). Falls es aber möglich ist, zB Sektor C nur mit 60% zu passieren - dafür aber Sektor D mit 45% möglich ist (=Durchschnitt ~53%) wäre dieser der bessere Ansatz. Hierbei muss auch auf die "erwartete" und gegeben Länge der Sektoren (und der Sektorkombination) geachtet werden. Obiger Ansatz ist zB nicht besser, wenn Sektor C doppelt so lang wie Sektor D ist (erster Ansatz: 1*70 + 0,5*30 = ~43% - zweiter Ansatz: 1*60 + 0,5*45 = ~42%)
## Ergebnis
Siehe Endergebnis unten

## Update 20.05.2016
Bisher konnte aus Zeitgründen noch keine Zeit in das eigentliche Brain investiert werden. Wie bereits erwähnt wird auch hier nur eine abgespeckte Version möglich sein - da der eigentliche Plan mit 3 Projektmitgliedern festgesetzt war.
Zumindest umzusetzen ist folgendes: Es muss eine Schnittstelle zur Verfügung stehen, die von der Sensorik bei jedem Interrupt mit Daten (der aktuellen Zeit für den letzten Sektor) befüllt werden kann. Das "Brain" legt diese Daten dann in einen (möglicherweise) nicht-flüchtigen Speicher ab. Zusätzlich werden beim Starten des "Brains" einige vordefinierte Runden (mit genauen Sektor-Geschwindigkeiten) hinterlegt, die im ersten Schritt periodisch vom "Brain" an die Leistungssteuerung übertragen werden können.
Wenn Zeit bleibt ist hier natürlich ein anderer Ansatz das Ziel: Die Informationen, die das "Brain" von der Sensorik erhält sollte persistent abgelegt werden und es sollte zB einen Hintergrundprozess geben, der laufend historische und aktuelle Informationen über Sektoren, Zeiten und Geschwindigkeiten in Verhältnis setzt und daraus eine mögliche besser (bzw. optimale) Geschwindigkeit für einen Sektor errechnet (und damit die Zeit für den Sektor - und letztlich für die ganze Runde optimiert).
Die Information die von der Sensorik an das Brain übergeben wird muss folgende Informationen beinhalten:
* eindeutige ID des Sensors (bzw. Sektors) der gerade ausgelöst hat
* die lt. Clock-Task errechnete Zeit (vom Start der Applikation weg)
* den für diesen Sektor von der Leistungssteuerung verwendeten Power-Wert
* eindeutige ID der Liste aller Power-Werte die zu obigem Power-Wert gehören

Anhand dieser vier Werte kann das "Brain" folgende Informationen ableiten:
* Wie lange hat es gedauert, bis der zu ID des Sensors gehörige Sektor abgeschlossen wurde
* Mit welcher Geschwindigkeit wurde dieser Sektor durchfahren und dank der ID zur Liste der Power-Werte auch: welche Geschwindigkeit war (potentiell) die Eintrittsgeschwindigkeit in den Sektor (durch jene Informationen die vom vorherigen Sektor bereits erhalten wurden)
* Es hat ein Sektor fälschlicherweise nicht ausgelöst (zB an Sensor 1 folgt - statt Sensor 2 - Sensor 3) - diese Information kann zB in der DB hinterlegt werden

Diese Informationen sind anschließend die Basis für die Weiterverarbeitung und Berechnung der nächsten, zu versuchenden, Power-Werte.

## Endergebnis - 23.06.2016
Basierend auf dem Update vom 20.05.2016 wurde eine Schnittstelle (NodeJS Applikation) entwickelt, die per UDP Broadcast Runden-Informationen beim Durchlaufen des letzten Sektors vom Board erhält. Diese Daten werden in ein JSON-Format übertragen und auf einer NoSQL (MongoDB) persistiert. Außerdem gibt es in dieser Applikation eine kleine GUI-Anwendung, die via Sockets von neuen Daten informiert wird und die letzte Zeit, inklusive den letzten Power-Value, pro Sektor anzeigt.
Außerdem wurde eine weitere NodeJS Applikation entwickelt, über die testweise Runden, die aus einem Pool von fix hinterlegten Runden in einer NoSQL Datenbank (MongoDB) gezogen werden, periodisch an das Board (per UDP Broadcast) versendet werden. Das Board (konkret der Receiver) reagiert auf diese Messages und informiert den Track-Supervisor über die neuen Power Values.
Da es aus Zeitgründen nichtmehr möglich war, einen eigentlichen Algorithmus für die Berechnung von Power Values zu implementiert, wurde eine alternative entwickelt:
Über die bereits angesprochene GUI hat der Benutzer die Möglichkeit, Power Values pro Sektor zu hinterlegen und diese per OK an das Board zu übermitteln. Auch hier wird die Information per UDP Broadcast an das Board gesendet und vom Receiver entgegengenommen.

![GUI](https://cloud.githubusercontent.com/assets/11660224/16304823/72df7f7e-3957-11e6-9c94-ca8c6108ade0.png)


# Code-Passagen
Der hier ersichtliche Code beschreibt die Prozesse nur grob und ist in seiner Einheit nicht vollständig und daher auch nicht ausführbar.

## Empfangen 
```javascript
var SERVER_PORT = 55555;
var BROADCAST_ADDR = "255.255.255.255";
var dgram = require('dgram');
var udpServer = dgram.createSocket('udp4');

udpServer.bind(SERVER_PORT);

udpServer.on('listening', function () {
    var address = udpServer.address();
    console.log('UDP Server listening on ' + address.address + ":" + address.port);
    udpServer.setBroadcast(true);
});

udpServer.on('message', function (message, rinfo) {
    // message is the received message of the udp broadcast
});
```

## Versenden 
```javascript
var PORT = 44444;
var BROADCAST_ADDR = "255.255.255.255";
var dgram = require('dgram');
var client = dgram.createSocket("udp4");

client.bind(function() {
    client.setBroadcast(true);
    // ...
    setInterval(broadcastNew, 5000);
});

// ...
function broadcastNew() {
    // ...
    RoundModel.find({"roundId": pad(i, 3).toString()}, function (err, docs) {
        i++;
        var message = docs[0].id + ";" + docs[0].powerValue + ";" +
        docs[1].id + ";" + docs[1].powerValue + ";" + docs[0].roundId + ";";
        client.send(message, 0, message.length, PORT, BROADCAST_ADDR, function() {
            console.log("Sent '" + message + "' - " + new Date());
        });
    });
}
```

## Persistieren
```javascript
client.on('message', function (message, rinfo) {
    if (message.toString() !== "WELCOME!") {
        var prevTicks = -1

        buffer = Buffer.from(message);
        eseData = new EseModel();
        eseData.id = buffer.readInt32BE();
        eseData.ticks = buffer.readInt32BE(4);
        eseData.roundInformation = buffer.readInt32BE(8);
        eseData.powerValue = buffer.readInt32BE(12);

        prevTicks = getPreviousTickCount(eseData.id)
        var sectorData1 = {}
        sectorData1.sectorId = eseData.id
        sectorData1.sectorPower = eseData.powerValue
        sectorData1.sectorTime = eseData.ticks - prevTicks
        sectorData1.ticks = eseData.ticks
        sectorCache[sectorData1.sectorId] = sectorData1

        eseData.sectorTime = sectorData1.sectorTime

        if (prevTicks > 0) {
            eseData.save(function (err) {
                if (err) {
                    console.log("err=", err);
                }
            });
        }
   // ...
   }
});
```