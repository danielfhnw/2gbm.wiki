## Unit Tests
Die folgenden Skripts können ohne Anpassungen verwendet werden, um die einzelnen Hardwareelemente zu prüfen.

## change_hold.py
Dieses Skript ändert die Freischaltung des Drehmoments. Als Argument soll entweder 1 oder 0 übergeben werden.
```
python \path\to\change_hold.py 0
```
So werden die Motoren freigeschaltet, so dass sie sich von Hand bewegen lassen.

### changeID.py
Dieses Skript kann zum Ändern der ID eines Motors verwendet werden. Als Argumente müssen die alte und die neue ID des Motors übergeben werden.
```
python \path\to\changeID.py 1 4
```
Dieser Befehl spricht den Motor mit der ID 1 an und ändert sie auf 4. Es muss beachtet werden, dass jede ID nur einmal auf dem Bus vorkommen darf.

### changeID_SC.py
Dieses Skript funktioniert gleich wie `changeID.py` aber ist für SC Servos programmiert.

### get_position_wheel.py
Dieses Skript gibt die Positionen der Motoren im Wheel-Modus zurück

### get_position_servo.py
Dieses Skript gibt die Positionen der Motoren im Servo-Modus zurück

### joystick.py
Dieses Skript greift die Joystick-Daten vom Nano ab und gibt sie auf dem Terminal aus. 
Das Programm kann mittels `Ctrl+C` abgebrochen werden.

### P2P_utils.py
Dieses Modul bietet die nötigen Funktionen für die [Übung L](https://github.com/danielfhnw/2gbm/wiki/%C3%9Cbungen#l_movep2ppy).

### ping.py
Dieses Skript probiert alle IDs von 1-20 durch und zeigt welche Motoren angehängt sind.

### reset_offset.py
Dieses Skript setzt die Positionsoffsets im Servomodus zurück.

### set_position_servo.py
Dieses Skript kann dazu verwendet werden, um die Motoren auf einen gewünschten Sollwert zu bewegen.
```
python \path\to\set_position_servo.py 100 200
```
So wird der Motor 1 auf die Position 100 und der Motor 2 auf die Position 200 bewegt.

### set_speed.py
Dieses Skript kann dazu verwendet werden, um die Motoren mit einer gewünschten Sollgeschwindigkeit zu bewegen.
```
python \path\to\set_speed.py 200
```
So wird der Motor 1 mit Geschwindigkeit 200 bewegt.


### zero_motors.py
Dieses Skript setzt die Positionsoffsets im Servomodus entsprechend der Motorposition. Empfehlenswert ist der Einsatz nach `reset_offset.py`.

## Integration Tests
Die folgenden Skripts können ohne Anpassungen verwendet werden, um die Verknüpfung zwischen den Hardwareelementen zu prüfen.

### joystick2motor.py
Dieses Skript liest die vertikale Achse des Joysticks aus und übergibt sie als Geschwindigkeitssollwert einem Motor. Die ID des zu steuernden Motor mus als Argument mitgegeben werden.
```
python \path\to\joystick2motor.py 2
```
Das Programm kann mittels `Ctrl+C` abgebrochen werden.