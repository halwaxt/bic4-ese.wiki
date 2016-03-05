Grundsätzlich soll mit dem Anschluss des Tiva C Boards möglich sein, das Auto auf der Bahn autonom in Betrieb zu nehmen. Dazu soll eine Basisstrategie implementiert werden ("Default Settings"), die das Fahrzeug mit 70% der Leistung betreibt.

#PWM Controller
Der Controller funktioniert rundenbasiert und braucht alle dafür notwendigen Steuerdaten vor Beginn der Runde. Dafür stehen ihm zwei Speicherbereiche zur Verfügung, die abwechselnd verwendet werden. So lange Speicher "EVEN" verwendet wird, ist dieser gesperrt. Der "ODD" Speicher kann in der Zwischenzeit beschreiben werden. Mit dem Ende der Runde versucht der PWM Controller den jeweils anderen Speicherbereich zu verwenden und dessen Steuerdaten umzusetzen.

