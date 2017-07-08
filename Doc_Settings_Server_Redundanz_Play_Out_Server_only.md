# Server-Redundanz - Liveschaltung des redundanten Play-Out-Servers
### Allgemein
Siehe [Server-Redundanz - Liveschaltung der redundanten Serverlinie](Doc_Settings_Server_Redundanz)

### Wechsel des aktiven Play-Out-Servers
Neben dem Wechsel der gesamten Serverlinie (Haupt-Server, Play-Out-Server, Stream-Server) ist es auch möglich, z.B. nur den Play-Out-Server zu wechseln. Das kann nützlich oder nötig sein, wenn z.B. der Play-Out-Server defekt ist oder längere Wartungsarbeiten dort durchgeführt werden müssen.
Folgende Schritte sind dazu nötig. 

In den Admin-SRB Einstellungen:

 1. Einstellung der Server-Linie in den Admin-SRB-Einstellungen ändern (z.B. von A-A_A auf A-B-A)

Auf dem zu aktivierenden Play-Out-Server:

 2. DB-Zugang überprüfen, falls nötig ändern
 3. Pfad in der mpd-config zu dem Audioverzeichnis überprüfen, falls nötig
 4. Audioverbindung auf diesen Play-Out-Server umstecken

#### Im Detail

 Zu 1. Via Admin-SRB-Intra, Hauptmenü [Weitere/Einstellungen/Einstellungen listen] [Server aktiv] aufrufen und ändern

 Zu 2. Auf dem zu aktivierenden Play-Out-Server die Datei "srb-tools/db_config.py" aufrufen und falls nötig Zugangsadaten ändern

 Zu 3. Auf dem zu aktivierenden Play-Out-Server die Datei "srb-mpd/mpd.conf" aufrufen und falls nötig in den Abschnitten 

  * [music_directory] und
  * [playlist_directory]

 die Pfade ändern, sodass mpd die Daten vom aktiven Server bezieht.