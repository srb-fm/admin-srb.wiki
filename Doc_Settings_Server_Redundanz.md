# Server-Redundanz - Liveschaltung der redundanten Serverlinie
### Allgemein
Das Play-Out-System besteht aus Haupt-Server, Play-Out-Server und Stream-Server.
Haupt- und Play-Out-Server sind redundant ausgeführt und arbeiten in der Regel in der jeweiligen "Linie", z.B.:
* Haupt-Server A --- Play-Out-Server A
* Haupt-Server B --- Play-Out-Server B


### Grundeinstellungen Server
* Server A ist z.B. aktiver Hauptserver mit Play-Out-Server-A (A/A)
* Server B laeuft als redundanter Ersatzserver mit Play-Out-Server-B


### Z.B. Server B im Redundanzmodus
* Syncronisation der Datenbank auf Server B mit DB auf Server A

  Täglich erfolgt die Synchronisation der Datenbank 
  mit der DB-Sicherung vom Abend. Zeit, siehe [systemweite crontab ](https://github.com/srb-fm/admin-srb/blob/master/stuff/crontab_sys_entrys.template)

* Synchronisation der Play-Out-Dateien 

  Täglich erfolgt die Synchronisation der Play-Out Dateien:
  Infotime, Sendung. Lay-Out, Rotation, Zeit, siehe [systemweite crontab ](https://github.com/srb-fm/admin-srb/blob/master/stuff/crontab_sys_entrys.template)

### Liveschaltung von z.B. Server B/B
Durch die Daten- und Media-Synchronisation sollte Server B 
am Abend jeden Tages die aktuellen Daten haben.
Zur Liveschaltung wäre folgendes nötig auf Server B:

* Intra/Einstellungen/Server aktiv ändern auf: B/B/A (Dies muss nur im Fall einer "ausserplanmässigen" Umstellung manuell durchgeführt werden. Sonst wird es durch das tool [server_active_update.py] erledigt)
* Intra/Einstellungen/Musik-Rotation Play-Out-Server Param 1: Pfad zu Rotation Server B ändern

Falls Play-Out-Server-B nicht läuft

* Play-Out-Server-B starten
* Falls die Playlist leer ist, manuell einige Songs zufügen
* Sende-Audioausgänge auf Play-Out-Server-B umstecken
* Ab dem nächsten Stundenwechsel sollte die neue Linie normal laufen
* Dropbox auf Server A deaktivieren und auf Server B aktivieren

Wichtg!!
* Syncronisierungsscripts auf Server B deaktivieren
* Updatescript zur Aktualisierung der Einstellung [Server aktiv] auf Server B deaktivieren
* Backupscripts auf Server A deaktivieren und auf Server B aktivieren

