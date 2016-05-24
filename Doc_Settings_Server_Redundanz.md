# Server-Redundanz und Liveschaltung des redundanten Servers
### Allgemein
Das Play-Out-System besteht aus Haupt-Server, Play-Out-Server und Stream-Server.
Haupt- und Play-Out-Server sind redundant ausgeführt und arbeiten in der Regel in der jeweiligen "Linie":
* Haupt-Server A --- Play-Out-Server A
* Haupt-Server B --- Play-Out-Server B


### Grundeinstellungen Server
* Server A ist aktiver Hauptserver mit Play-Out-Server-A (A/A)
* Server B ist fertig konfiguriert
* Server B laeuft bereits als redundanter Ersatzserver


### Server B im Redundanzmodus
* Syncronisation der Datenbank mit Server A
  Um 5:15 Uhr erfolgt die Synchronisation der Datenbank 
  mit der DB-Sicherung vom vorhergehenden Abend

* Synchronisation der Play-Out-Dateien 
  Um 5:30 erfolgt die Synchronisation der Play-Out Dateien:
  Infotime, Sendung. Lay-Out, Rotation

### Liveschaltung von Server B/B
Durch die Daten- und Media-Synchronisation sollte Server B 
am Morgen jedes Arbeitswochentages die aktuellen Daten haben.
Zur Liveschaltung wäre folgendes nötig:

* Intra/Einstellungen/Server aktiv ändern auf: B/B/A 
* Intra/Einstellungen/Musik-Rotation Play-Out-Server Param 1: Pfad zu Rotation Server B ändern
* Play-Out-Server-B starten
* Falls die Playlist leer ist, manuell einige Songs zufügen
* Sende-Audioausgänge auf Play-Out-Server-B umstecken
* Ab dem nächsten Stundenwechsel sollte die neue Linie normal laufen
* Backupscripts auf Server A deaktivieren und auf Server B aktivieren
* Dropbox auf Server A deaktivieren und auf Server B aktivieren
