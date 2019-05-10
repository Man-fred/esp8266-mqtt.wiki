# Board-Auswahl
Getestet und im Einsatz ist der Sketch mit "NodeMCU 0.9 (ESP 12 Module)" und "LOLIN(WEMOS) D1 R2 & mini"

Nach Auswahl des Boards unbedingt Flash size auf "4M (3M SPIFFS)" umstellen.

Der Sketch kann direkt über USB übertragen werden oder, bei den im Haus verteilten Chips, "over-the-air". Dazu 
 - Menü _**Sketch -> Kompilierte Binärdatei exportieren**_ auswählen. Die erzeugte Datei ist im Sketch-Verzeichnis und kann von dort aus in das PHP-Verzeichnis verschoben werden. Die Datei muss noch umbenannt werden mit der Version vorweg und die aktuelle Version muss in der ota.php übereinstimmen.