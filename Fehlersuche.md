## Häufige Fehler

### Kommunikationsproblem mit dem Motorenboard
```
[TxRxResult] There is no status packet!
```
Mögliche Ursachen:
- Falsche Motor ID
- Motor nicht eingesteckt
- Keine 12V Speisespannung am Board
- Falscher COM-Port im .env File

```
portHandler -> port_not_found
```
Mögliche Ursachen:
- Falscher COM-Port im .env File
- Falscher Dateiname des .env File
- Keine 12V Speisespannung am Board

### Kommunikationsproblem mit dem Arduino
```
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xfa in position 4: invalid start byte
```
Programm neu starten

### Python Probleme
```
ModuleNotFound
```
Mögliche Ursachen:
- Bibliotheken nicht in virtuellem Environement installiert
- doppelter .venv Ordner / doppeltes virutal Environement
- System-Python-Pfad anstelle des virtuellen Environements verwendet

### Motorenfehler / -warnung
```
Overheat error !
```
Mögliche Ursachen:
- Motor überhitzt --> ausstecken, abkühlen lassen und nochmal probieren
