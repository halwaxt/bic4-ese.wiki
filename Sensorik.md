# Grundsätzlicher Gedanke
Im ersten Schritt werden die Werte der Sensoren (rein mechanisch, magnetisch oder licht-basierend) vom "Sensor Reader" gepollt. Gleichzeitig versorgt der Sensor Reader (oder der Sensor selber?) den PWM Controller mit der Information, welche Schranke soeben durchbrochen wurde (auf Basis dieser Information "switcht" der PWM Controller zu den richtigen Sektoren-Daten).
Die Sensor-Daten werden im "Sensor Reader" gehalten und mit den Timestamps angereichert ("Start" = "End" vom letzten Sensor, "End" = Zeitpunkt d. Interrupts d. Sensors). Nach dem Drücken des "Start" Buttons werden die Daten mit der aktuellen Runden-Information angereichert und an das Brain weitergeleitet.

## Basisfunktionalität
Als Minimum ist es notwendig dass der "Sensor Reader" die Daten vom Interrupt eines Sensors pollt. Der Interrupt wird gleichzeitig an den PWM Controller weitergegeben (oder von einer anderen Ebene dorthin weitergeschickt). Danach erfolgt via UDP eine Weiterleitung der Rundenzeit (siehe oben) an das Brain.

## Erweiterte Funktionalität
Bei erfolgreicher Umsetzung der Basisfunktionalität ist es wünschenswert mehrere Sensoren auf der Bahn anzubringen, um die den PWM Controller differenzierter ansteuern zu können. In diesem Fall wird auf den Interrupt genauso "gehorcht", aber es werden die Sensoren-Werte gehalten, bis via GPIO Button ein "Start" signalisiert wird. Danach werden die Sensoren-Werte wie beschrieben angereichert und in Array-Form ans Brain weitergegeben.