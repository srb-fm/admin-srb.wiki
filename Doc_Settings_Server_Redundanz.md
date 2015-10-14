# Server-Redundanz und Liveschaltung des redundanten Servers
### Allgemein
Das Play-Out-System besteht aus Haupt-Server, Play-Out-Server und Stream-Server.
Haupt- und Play-Out-Server sind redundant ausgeführt und arbeiten in der Regel in der jeweiligen "Linie":
* Haupt-Server A (Server 3) --- Play-Out-Server A (Play-Out-Server-3)
* Haupt-Server B (Server 4) --- Play-Out-Server B (Play-Out-Server-4)


### Grundeinstellungen Server
* Server 3 ist aktiver Hauptserver mit Play-Out-Server-3 (A/A)
* Server 4 ist fertig konfiguriert, siehe Anleitung: srb-server-4-settings
* Server 4 laeuft bereits als redundanter Ersatzserver


### Server 4 (B) im Redundanzmodus
* Syncronisation der Datenbank mit Server 3 (A)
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
* Play-Out-Server-B starten
* Falls die Playlist leer ist, manuell einige Songs zufügen
* Sende-Audioausgänge auf Play-Out-Server-B umstecken
* Ab dem nächsten Stundenwechsel sollte die neue Linie normal laufen
* Backupscripts auf Server A deaktivieren und auf Server B aktivieren
* Dropbox auf Server A deaktivieren und auf Server B aktivieren
