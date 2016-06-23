# Autonomous Carrera/Driver Challenge

Ziel des Projekts AC/DC ist die Steuerung einer Carrera Go Bahn mit einem Tiva C Board. Über Infrarot-Sensoren soll ermittelt werden, wo auf der Bahn sich das Auto befindet und wie lange es für einen Sektor (Abstand zwischen zweiter Sensoren) braucht. Durch einen magischen Optimierungsprozess wird eine mögliche Optimierung der Sektor (und damit Rundenzeit) errechnet und die Power des Autos dahingehend gesteuert.

Die Kernkomponenten sind folgende:
* Leistungssteuerung: Diese erfolgt mittels PWM. Siehe [Artikel](https://github.com/halwaxt/bic4-ese/wiki/Leistungssteuerung-mit-PWM)
* Sensorik : Siehe [Artikel](https://github.com/halwaxt/bic4-ese/wiki/Sensorik)
* Brain: Siehe [Artikel](https://github.com/halwaxt/bic4-ese/wiki/Brain)

Eine Übersicht zur Beschreibung der Meilensteine ist [hier](https://github.com/halwaxt/bic4-ese/wiki/Meilensteine---Detaillierte-Beschreibung) verfügbar.

Die Kommunikation zwischen den Komponenten wird [hier](https://github.com/halwaxt/bic4-ese/wiki/Kommunikationsmodelle) kurz beschrieben.

Aktueller Stand 3. April 2016: [Video AC/DC](https://onedrive.live.com/embed?cid=ADF7983DBF667D42&resid=ADF7983DBF667D42%2111586&authkey=AC3hiO-qRwBEBac)