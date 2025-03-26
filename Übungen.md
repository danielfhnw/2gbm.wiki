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
Bevor mit der Rückwärtstransformation begonnen werden kann, müssen die Sollpositionen der Motoren aus den Sollwinkeln berechnet werden können. Dazu sind die beiden Funktionen `get_servo1` und `get_servo2` zu implementieren. Damit kein Offset mitgerechnet werden muss, bietet sich [zero_motors.py](https://github.com/danielfhnw/2gbm/wiki/Testprogramme#zero_motorspy) an, um die Motoren zu nullen.

Der Input in die Funktion ist ein Sollwinkel in Radianten.

Als Output wird die Sollposition des jeweiligen Motors gewünscht. ACHTUNG: Aufgrund von Datentypenkonversionen im Servo ist der Sollwert des Motors im Negativen invertiert (z.B. -400 -> -32'368 und -30'000 -> -2768).


## g_invKin.py
Als Einstieg soll die Rückwärtstransformation für den Motor 2 im Koordinatensystem 3 berechnet werden.

![](https://raw.githubusercontent.com/wiki/danielfhnw/2gbm/images/InvKinG.drawio.png)

Die Inputs in die Funktion sind die x- und y-Koordinate des Zielpunktes.

Als Output wird die Sollposition des Motors 2 gewünscht.

## h_check_workspace.py
Danach soll eine Funktion implementiert werden, die prüft, ob ein gewünschter Punkt im Arbeitsbereich liegt. Die Konfiguration wird auf Ellenbogen links fixiert.

![](https://raw.githubusercontent.com/wiki/danielfhnw/2gbm/images/Workspace.drawio.png)

Die Inputs in die Funktion sind erneut die x- und y-Koordinate des Zielpunktes.

Als Output entweder True oder False gewünscht, je nach dem ob der Punkt innerhalb oder ausserhalb des Arbeitsbereichs ist.

## i_invKin.py
Schlussendlich soll die Rückwärtstransformation für das gesamte 2GBM im Koordinatensystem 1 berechnet werden.

![](https://raw.githubusercontent.com/wiki/danielfhnw/2gbm/images/InvKinI.drawio.png)

Die Inputs in die Funktion sind erneut die x- und y-Koordinate des Zielpunktes.

Als Output werden die Sollpositionen der Motoren gewünscht.

# Synchronisierte Bewegungen
Das Ziel dieser Übungsserie ist, die Bewegungen der beiden Motoren so aufeinander abzustimmen, dass sie gleichzeitig fertig sind.

## j_syncMove.py
Die in der Übung [i_invKin.py](https://github.com/danielfhnw/2gbm/wiki/%C3%9Cbungen#i_invkinpy) erarbeiteten Sollpositionen der Motoren sollen nun um eine Sollgeschwindigkeit erweitert werden, die es ermöglicht, dass beide Motoren gleichzeitig fertig sind.

Die Inputs in die Funktion sind die Positionen und Sollwerte der Motoren.

Als Output werden die beiden Sollgeschwindigkeiten der Motoren gewünscht.

## k_syncMove.py
Da in gewissen Anwendungen eine Maximalgeschwindigkeit nicht überschritten werden darf oder man bewusst langsamer fahren möchte, sollen die Sollgeschwindigkeiten entsprechend skaliert werden. In dieser Übung gilt eine Maximalgeschwindigkeit von 1000.

Die Inputs in die Funktion sind die unskalierten Sollgeschwindigkeiten.

Als Output werden die beiden skalierten Sollgeschwindigkeiten gewünscht.

# P2P-Bewegungen
Das Ziel dieser Übungsserie ist, dass ein vordefinierter Pfad in P2P-Bewegungen abgefahren werden kann.

## l_moveP2P.py
Da aus den vorherigen Übungen die Grundbausteine erarbeitet sind, gilt es nun diese zusammenzuhängen. 
In dieser Übung sollen die Punkte aus dem JSON-File sequentiell angefahren werden.
