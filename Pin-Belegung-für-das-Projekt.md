# Wedos mini R2
 - I2C Scanner
   - D1 (5)= SCL
   - D2 (4)= SDA
 - OneWire-Bus D4 (2), collision with builtin LED on WeMos D1 Mini (2)
   - D3 (0) 
 - BUILTIN_LED
   - D4 (2)
 - Schaltausgang S2 - S4, zur Zeit überlagert mit BUILDIN_LED
   - D0 (16) Sollte nur als Ausgang genutzt werden, als Eingang verdrahtet als Sleep 
   - D5 (14)
   - D6 (12) nur falls Reed2 deaktiviert, ist der PIN als Ausgang verfügbar
 - Reed-Kontakt 1 - 2 fuer Alarmanlage
   - D7 (13)
   - D6 (12)
 - Probleme
   - D8 (15) Down bei Boot, kann im Sketch eigentlich geschaltet werden, führt aber mit einem Relaisboard zum Sleep

# NodeMcu V0.9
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

# ESP8266 allgemein
 - Pin 9 and 11 (allgemein GPIO6-GPIO11) These may be used as IO if flash chip works in DIO mode (as opposed to QIO, which is the default one). [1](http://arduino.esp8266.com/Arduino/versions/2.0.0/doc/reference.html)
 - on boot: GPIO15 down, GPIO0 up, GPIO2 It is considered safer to pull it high with a resistor on boot [2](https://www.esp8266.com/wiki/doku.php?id=esp8266_gpio_pin_allocations#pin_functions)
 - analogRead(A0). Input voltage range is 0 — 1.0V. [1](http://arduino.esp8266.com/Arduino/versions/2.0.0/doc/reference.html)
