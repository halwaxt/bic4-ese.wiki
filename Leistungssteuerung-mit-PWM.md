Der Trafo liefert etw 15V. Im Original wird mit einem seriellen Handregler die Spannung am Auto zwischen 0 und der max. Spannung reguliert. Mit einer PWM liegt immer die volle Spannung an, aber eben nicht immer :-)

###PWM Controller
Der PWM Controller steuert den Motor Controller (Booster Pack DRV8848) und funktioniert __rundenbasiert__ (Track). Er hat Zugriff auf zwei Datenstrukturen (Trackstore), die die aktuelle und die nächste Runde repräsentieren. Zu einer Zeit ist vom Controller immer eine Datenstruktur gesperrt, die andere kann von einem anderen Task beschrieben werden (Mutex ?). 

Nach Ablauf einer Runde versucht der PWM Controller __die andere__ Datenstruktur zu sperren und deren Leistungsvorgaben umzusetzen. Gelingt das nicht, bleibt es bei der vorherigen Struktur.

###Track Writer
Der Track Writer empfängt über einen geeigneten Mechanismus (Queue/Mailbox) Leistungsdaten für die nächste Runde und versucht eine der beiden Trackstores zu sperren und die empfangenen Daten zu schreiben.

###Track Endpoint
Der Track Endpoint lauscht via TCP (UDP?) auf eingehende __PowerTracks__ und stellt diese über eine Queue/Mailbox dem TrackWriter zur Verfügung. 

PowerTrack

    id: ein Byte um die Sollwerte zu identifizieren
    Array[1..Anzahl der Sensoren]: Prozentwert für die Leitungssteuerung

Die id ist wichtig, um später die gemessenen "ist" Werte (Timestamps) mit den "soll" Werten des Power Tracks vergleichen zu können.