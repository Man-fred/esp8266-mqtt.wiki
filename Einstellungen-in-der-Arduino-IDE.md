# Board-Auswahl
## ESP8266
Getestet und im Einsatz ist der Sketch mit "NodeMCU 0.9 (ESP 12 Module)" und "LOLIN(WEMOS) D1 R2 & mini"

Nach Auswahl des Boards unbedingt Flash size auf "4M (2M SPIFFS)" umstellen .
Achtung: Die SPIFFS-Größe wurde verkleinert von 3M (Version 1) auf 2M (Version2). Deshalb müssen alle Dateien für den Webserver aus Verzeichnis esp8266-mqtt\esp8266-mqtt\data erneut hogeladen werden. Die Konfiguration bleibt aber erhalten.

## ESP32
Experimentelle Einstellung für NodeMCU ESP-32S: Board ESP32-DEV Module, Flash 4M, Partition Scheme Minimal SPIFFS (1.9MB APP with OTA, 190kB SPIFFS)

## Arduino-IDE
Der Sketch kann direkt über USB übertragen werden oder, bei den im Haus verteilten Chips, "over-the-air". Dazu 
 - Menü _**Sketch -> Kompilierte Binärdatei exportieren**_ auswählen. Die erzeugte Datei ist im Sketch-Verzeichnis und kann von dort aus in das PHP-Verzeichnis verschoben werden. Die Datei muss noch umbenannt werden mit der Version vorweg und die aktuelle Version muss in der ota.php übereinstimmen.