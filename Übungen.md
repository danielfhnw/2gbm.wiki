# Vorwärtstransformation
Das Ziel dieser Übungsserie ist, die Vorwärtstransformation so zu berechnen, dass die Position der Zeigerspitze relativ zum Koordinatensystem 0 mit Nullpunkt im Joystickmittelpunkt angezeigt werden kann.

Dazu wird sich in den folgenden Übungen in Zwischenschritten an die Lösung herangetastet. Als Grundlage dient die folgende Definition der Koordinatensysteme.

BILD

## a_remap.py
Bevor mit der Vorwärtstransformation begonnen werden kann, müssen die Winkel aus den Encoderwerten berechnet werden. Dazu sind die beiden Funktionen `get_angle1` und `get_angle2` zu implementieren. 

Der Input in die Funktion ist ein Positionswert des Encoders zwischen 0 und 4096. Dieser ist aufgrund der Montage des Motors nicht auf das Koordinatensystem ausgerichtet. Die Nullpunktlage sowie die Drehrichtung kann aus dem obenstehenden Bild abgeleitet werden.

Als Output wird der Winkel `theta1` bzw. `theta2` gewünscht. Da die Winkelfunktionen periodisch sind, müssen die Winkel nicht in einem speziellen Bereich sein. Das heisst, dass beispielsweise entweder $-\pi$ oder $3\pi/2$ ausgegeben werden kann.

## b_forwKin.py

## c_forwKin.py

## d_forwKin.py

## e_forwKin.py

# Rückwärtstransformation
