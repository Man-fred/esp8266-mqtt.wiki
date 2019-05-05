# Welcome to the esp8266-mqtt wiki!
## Pin-Belegung für das Projekt
### Wedos mini R2
 - I2C Scanner
   - D1 (5)= SCL
   - D2 (4)= SDA
 - OneWire-Bus D4 (2), collision with builtin LED on WeMos D1 Mini (2)
   - D3 (0) 
 - BUILTIN_LED
   - D4 (2)
 - Schaltausgang S2, zur Zeit überlagert mit BUILDIN_LED
   - D4 ??
 - Reed-Kontakt 1 fuer Alarmanlage
   - D7 
 - Reed-Kontakt 2 fuer Alarmanlage
   - D6
 - mögliche Schaltausgänge
   - D5
   - D8

### NodeMcu V0.9
 - I2C Scanner
   - D1 (5)= SCL
   - D2 (4)= SDA
 - BUILTIN_LED
   - D0 (16)
 - OneWire-Bus
   - D4 (2) 
 - Schaltausgang S2
   - D3
 - Reed-Kontakt 1 fuer Alarmanlage
   - D7
 - Reed-Kontakt 2 fuer Alarmanlage
   - D6

