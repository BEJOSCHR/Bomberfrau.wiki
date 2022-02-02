# Allgemeines:

Bomberfrau ist ein Klon des bekannten Arcade und Konsolenspiels „Bomberman“.  

Die Software ist dabei nur über einen Online-Multiplayer-Modus spielbar.  
 
Das Spiel ist ohne eine lokale Installation über die .jar Datei benutzbar und kann über das Internet über die [Github-Webpage](https://github.com/BEJOSCHR/Bomberfrau) des Projektes heruntergeladen werden.

# Systemvoraussetzungen:

Die Software wird lokal auf dem Rechner ausgeführt. 
Für die Benutzung wird Java vorausgesetzt, weitere Details sind unter 2.2.3 zu finden.

# Betriebssystem und Hardware:

Empfohlen:
- Prozessor: 2-Core @ 2 GHz
- Speicher: 500 MB RAM
- Graphics: iGPU @ 512 MHz
- Massenspeicher: 100 MB
- [Java SDK 17](https://docs.microsoft.com/en-us/java/openjdk/download)

Das Spiel wurde auf Windows 10, 11 und Linux getestet und nur dort ist eine Lauffähigkeit garantiert. Empfohlen werden die aktuellen Versionen der Betriebssysteme.  
> Das Spiel läuft grundsätzlich ebenfalls auf MacOS 12.X Montaray on M1, unbekannte Bugs und Fehler können hier nicht ausgeschlossen werden!

# Internet:

Für das Benutzen der Software ist eine bestehende und stabile Internetverbindung notwendig. 
Empfohlen wird eine Kabelverbundene Verbindung mit dem Internet, sowie eine 
Upload-/Download-Rate von jeweils 4 Mbps (Megabyte pro Sekunde).
Zum Testen Ihres Internets besuchen Sie [Speedtest](https://www.speedtest.net/).

# Java:

Für das Spiel ist eine Installation von Java zwingend notwendig. Das Spiel ist mit der aktuellen [Java Version 17](https://docs.microsoft.com/en-us/java/openjdk/download) getestet.

# Firewall:

Auf Systemen die Windows als Betriebssystem benutzen sollte beim Erstellen oder beim Beitreten eines Spieles Windows Firewall ein Fenster öffnen und um Erlaubnis bitten das Programm der Ausnahmen der Firewall hinzuzufügen.  

Benutzen Sie ein Antivirenprogramm mit einer eigenen Firewall, so müssen Sie das Spiel möglicherweise händisch der Ausnahmen hinzufügen. Lesen Sie sich dafür das jeweilige Benutzerhandbuch des Antiviren-Programmes durch, um dies zu erreichen.  

Auf Linux müssen Sie entweder die Firewall deaktivieren, oder die .jar Datei in dort den Ausnahmen hinzufügen. Bitte lesen Sie sich im Internet für Ihre jeweilige Linux-Distribution das Handbuch durch.

# Port-Freigabe:

Um eine Verbindung mit dem Server und den Clients herzustellen ist in den meisten Fällen eine Port-Freigabe im Router notwendig.  
Das Spiel benutzt dabei den Port 
```diff
- 55686 
```
Dieser sollte im Router, falls nicht bereits eine automatische Port-Freigabe eingestellt wurde, geöffnet werden.   
Bitte lesen Sie sich dafür das Handbuch ihres Routers durch.
