#Idee
Der Trafo der Bahn liefert etwa 15V. Im Original wird mit einem seriellen Handregler die Spannung am Auto zwischen 0 und der max. Spannung reguliert. Mit einer PWM liegt zwar immer die volle Spannung an, aber eben nicht immer :-). 

#Basics
In der ersten Version soll das Auto mit einem durchschnittlichen Leistungswert (z.B. 70%) betrieben werden und konstant im Kreis fahren. Über den Motor Controller (Booster Pack BOOSTXL-DRV8301) steuert das Tiva Board über PWM das Auto. Der Wert kann z.B. durch Tastendruck zwischen 0% und 100% variiert werden.

Das zur Verfügung stehende Booster Pack [BoosterPackXL-DVR8301-CB](http://www.ti.com/tool/BOOSTXL-DRV8301?keyMatch=boostxl%20drv8301&tisearch=Search-EN-Everything) ist für __dreiphasige bürstenlose__ Gleichstrommotoren gebaut. Der Carrera Motor ist aber ein __Bürstenmotor__, darum wird nur eine Phase verwendet. Das User Manual für den Motor Controller [8301](http://www.ti.com/lit/ds/slos719f/slos719f.pdf) gibt Aufschluss darüber, wie die Steuerung über PWM und SPI funktioniert.

Über SPI wird das Board prinzipiell in Betrieb genommen und die Betriebsparameter gesetzt. Zusätzlich werden zwei GPIO Pins auf dem Tiva Board für die Signalisierung der Zustände __FAULT__ und __OCT__ (Over Current or Temperatur) konfiguriert.

Da die Carrera go!!! Bahn Bürstenmotore verwendet, reicht die Ansteuerung einer Phase aus. Die Betriebsspannung wird als Differenz zwischen dem Ausgang __A__ zu common ground verwendet.

Der Motor wird mit einer PWM von 10ms betrieben. Diese Periode kann sicher noch verändert werden (etwa auf 50 bzw. 100ms).

![Tiva Board](https://onedrive.live.com/redir?resid=ADF7983DBF667D42!11642&authkey=!APsunPDiuBkHOTc&v=3&ithint=photo%2cjpg)
![Bahnanschlüsse](https://onedrive.live.com/redir?resid=ADF7983DBF667D42!11639&authkey=!AKcLFJABXZ0X5hU&v=3&ithint=photo%2cjpg)

#Erweiterung
Sobald die Basisvariante funktioniert, können weitere Schritte zur Verfeinerung des Konzepts unternommen werden.
##PWM Controller
Der PWM Controller steuert den Motor Controller und funktioniert __rundenbasiert__ (Track). Er hat Zugriff auf zwei Datenstrukturen (TrackStores EVEN und ODD), die die aktuelle und die nächste Runde repräsentieren. Zu einer Zeit ist vom Controller immer eine Datenstruktur gesperrt, die andere kann von einem anderen Task beschrieben werden (Mutex ?). 

Nach Ablauf einer Runde versucht der PWM Controller __die andere__ Datenstruktur zu sperren und deren Leistungsvorgaben umzusetzen. Gelingt das nicht, bleibt es bei der vorherigen Struktur.

##Track Writer
Der Track Writer empfängt über einen geeigneten Mechanismus (Queue/Mailbox) Leistungsdaten für die nächste Runde und versucht eine der beiden Trackstores zu sperren und die empfangenen Daten zu schreiben.

##Track Endpoint
Der Track Endpoint lauscht via TCP (UDP?) auf eingehende __PowerTracks__ und stellt diese über eine Queue/Mailbox dem TrackWriter zur Verfügung. 

PowerTrack

    id: ein Byte um die Sollwerte zu identifizieren
    Array[1..Anzahl der Sensoren]: Prozentwert für die Leitungssteuerung

Die id ist wichtig, um später die gemessenen "ist" Werte (Timestamps) mit den "soll" Werten des Power Tracks vergleichen zu können.