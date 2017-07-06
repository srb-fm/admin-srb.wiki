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

Zu 1. Via Admin-SRB-Intra, Hauptmenü [Weitere/Einstellungen/Einstellungen listen] [Server aktiv] aufrufen und ändern