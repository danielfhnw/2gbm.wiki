## Unit Tests
Die folgenden Skripts können ohne Anpassungen verwendet werden, um die einzelnen Hardwareelemente zu prüfen.

### joystick.py
Dieses Skript greift die Joystick-Daten vom Nano ab und gibt sie auf dem Terminal aus. 
Das Programm kann mittels `Ctrl+C` abgebrochen werden.

### ping.py
Dieses Skript probiert alle IDs von 1-20 durch und zeigt welche Motoren angehängt sind.

### changeID.py
Dieses Skript kann zum Ändern der ID eines Motors verwendet werden. Als Argumente müssen die alte und die neue ID des Motors übergeben werden.
```
python \path\to\changeID.py 1 4
```
Dieser Befehl spricht den Motor mit der ID 1 an und ändert sie auf 4. Es muss beachtet werden, dass jede ID nur einmal auf dem Bus vorkommen darf.

### get_position_wheel.py
Dieses Skript gibt die Positionen der Motoren im Wheel-Modus zurück

### get_position_servo.py
Dieses Skript gibt die Positionen der Motoren im Servo-Modus zurück

## Integration Tests
Die folgenden Skripts können ohne Anpassungen verwendet werden, um die Verknüpfung zwischen den Hardwareelementen zu prüfen.

### joystick2motor.py
Dieses Skript liest die vertikale Achse des Joysticks aus und übergibt sie als Geschwindigkeitssollwert einem Motor. Die ID des zu steuernden Motor mus als Argument mitgegeben werden.
```
python \path\to\joystick2motor.py 2
```
Das Programm kann mittels `Ctrl+C` abgebrochen werden.