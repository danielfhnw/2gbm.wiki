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

### Kommunikationsproblem mit dem Arduino
```
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xfa in position 4: invalid start byte
```
Programm neu starten