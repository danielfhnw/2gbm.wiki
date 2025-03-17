# Vorwärtstransformation
Das Ziel dieser Übungsserie ist, die Vorwärtstransformation so zu berechnen, dass die Position der Zeigerspitze relativ zum Koordinatensystem 0 mit Nullpunkt im Joystickmittelpunkt angezeigt werden kann.

Dazu wird sich in den folgenden Übungen in Zwischenschritten an die Lösung herangetastet. Als Grundlage dient die folgende Definition der Koordinatensysteme. Die IDs der Motoren werden auf 1 für den Motor näher am Joystick und 2 für den mit dem Zeiger definiert.

![](https://raw.githubusercontent.com/wiki/danielfhnw/2gbm/images/Koordinatensysteme.drawio.png)

## a_remap.py
Bevor mit der Vorwärtstransformation begonnen werden kann, müssen die Winkel aus den Encoderwerten berechnet werden. Dazu sind die beiden Funktionen `get_angle1` und `get_angle2` zu implementieren. 

Der Input in die Funktion ist ein Positionswert des Encoders zwischen 0 und 4096. Dieser ist aufgrund der Montage des Motors nicht auf das Koordinatensystem ausgerichtet. Die Nullpunktlage kann aus dem obenstehenden Bild abgeleitet werden. Die Drehrichtung soll entsprechend der [Rechte-Hand-Regel](https://de.wikipedia.org/wiki/Drei-Finger-Regel) implementiert werden.

Als Output wird der Winkel $\theta_1$ bzw. $\theta_2$ in Radianten gewünscht. Da die Winkelfunktionen periodisch sind, müssen die Winkel nicht in einem speziellen Bereich sein. Das heisst, dass beispielsweise entweder $-\pi$ oder $3\pi/2$ ausgegeben werden kann.

## b_forwKin.py
Als einfacher Einstieg wird nur ein Teil der Vorwärtstransformation betrachtet. Es gilt die Position der Zeigerspitze im Koordinatensystem 3 zu berechnen. Dazu wurde bereits ein Punkt p definiert, der die Zeigerspitze in der Nullpunktlage beschreibt. In dieser sowie den folgenden Übungen dieser Übungsserie soll nur die Funktion `forward_kinematics` bearbeitet werden.

![](https://raw.githubusercontent.com/wiki/danielfhnw/2gbm/images/KoordinatensystemeB.drawio.png)

Der Input in die Funktion ist der Encoderwert des Motors 2. Dieser wird mit der zuvor erstellten Funktion in $\theta_2$ umgerechnet.

Als Output wird der um $\theta_2$ gedrehte Punkt p gewünscht. Dies entspricht der Position der Zeigerspitze im Koordinatensystem 3.

## c_forwKin.py
Damit nicht nur Rotationen sondern auch Translationen einheitlich berechnet werden können, werden homogene Koordinaten und somit 4x4-Transformationsmatrizen eingeführt. Der Punkt p wird in den Nullpunkt vom Koordinatensystem 5 verschoben und dient als TCP. In dieser Übung soll nun die Position der Zeigerspitze im Koordinatensystem 2 berechnet werden. Dazu muss die zuvor erarbeitete Rotation noch um eine Translation erweitert werden. Der Abstand zwischen den Drehpunkten der Motoren beträgt 75 mm.

![](https://raw.githubusercontent.com/wiki/danielfhnw/2gbm/images/KoordinatensystemeC.drawio.png)

Der Input in die Funktion ist erneut der Encoderwert des Motors 2.

Als Output wird die Position der Zeigerspitze im Koordinatensystem 2 gewünscht.

## d_forwKin.py
Die zuvor erarbeitete Transformationskette soll nun um die Rotation des Motors 1 ergänzt werden. Dies entspricht der Koordinatentransformation ins Koordinatensystem 1.

![](https://raw.githubusercontent.com/wiki/danielfhnw/2gbm/images/KoordinatensystemeD.drawio.png)

Die Inputs in die Funktion sind der Encoderwert des Motors 2 und der Encoderwert des Motors 1.

Als Output wird die Position der Zeigerspitze im Koordinatensystem 1 gewünscht.

## e_forwKin.py
Zum Schluss muss noch der Abstand zwischen Joystick und Drehpunkt des Motors 1 als Translation ergänzt werden. Der Abstand beträgt 66 mm.

Die Inputs in die Funktion sind erneut der Encoderwert des Motors 2 und der Encoderwert des Motors 1.

Als Output wird die Position der Zeigerspitze im Koordinatensystem 0 gewünscht.

# Rückwärtstransformation
Das Ziel dieser Übungsserie ist, die Rückwärtstransformation so zu berechnen, dass die entsprechenden Motorpositionen für eine gegebene Position der Zeigerspitze angefahren werden können.

## f_inv_remap.py

## g_invKin.py

## h_check_workspace.py

## i_invKin.py
