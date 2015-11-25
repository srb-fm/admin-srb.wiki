# Server-Linien und Einstellungen
### Allgemein
Das Play-Out-System besteht aus Haupt-Server, Play-Out-Server und Stream-Server.
Haupt- und Play-Out-Server sind redundant ausgeführt und arbeiten in der Regel in der jeweiligen "Linie":
* Haupt-Server A --- Play-Out-Server A
* Haupt-Server B --- Play-Out-Server B


### Grundeinstellungen Server A und B
Identische Konfiguration, Serverspezifische Verzeichnisse sind in diesen Einstellungen hinterlegt:
* Server A Pfade a
* Server A Pfade b
* Server B Pfade a
* Server B Pfade b
* Server Name etc.
* Server Tools extern

### Grundeinstllungen Play-Out-Server A und B
Identische Tools, aber Konfiguration abhängig von verwendeten Hauptserver.
Folgende Einstellungen sind für den entsp. Hauptserver auf Play-Out-Server anzupassen:
* srb-tools/db_config.py
* srb-tools/mpd_config.py
* srb-mpd/mpd.conf

Generelle Einstellungen:
* Intra/Einstellungen/Tool Play-Out Scheduler auf Play-Out-Server