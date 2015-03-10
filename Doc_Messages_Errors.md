# Fehlermeldungen
Eine Zusammenfassung der wichtigsten Fehlermeldungen des Info-Systems.

### Error 001 Fehler beim Twittern [{-message-: -Status is a duplicate
* Das Infosystem stellt die Logmeldungen im Intervall von ca. 2 Minuten zur Verfügung. In seltenen Fällen kann es vorkommen, dass die letzte und die erste Meldung aufeinanderfolgender Durchläufe identisch ist. Dann wird dieser Fehler von der Twitter-API gemeldet. Tritt er nicht wieder auf, muß er nicht weiter beachtet werden.
* Wird ein solcher Fehler wiederholt gemeldet, dann handelt es sich um wiederkehrende Fehler des Sende-Systems, und man muß genauer nachschauen.

### Stream moeglicherweise down - (Statistik kann aus Icecast-Status nicht extrahiert werden) 
* Jede Stunde wird die Statistik des externen Streamservers abgefragt. Ist dieser nicht erreichbar, läuft offenbar auch kein Livestream. Es gilt den Serverstatus manuell zu prüfen. Möglicherweise war er nur kurzzeitig down. Eventuell muß der Stream auf dem internen Server neu gestartet werden.

### connect_url_2 We failed to reach a server..
* Meldung einer Funktion, die von Modulen verwendet wird, die Verbindungen zu externen Servern aufbauen. Dazu gehören z.B. OnAir-Anzeige, Programmvorschau, Podcastübertragung, Streamstatistik. In der Regel folgen darauf weitere Fehlermeldungen die erkennen lassen um welches Modul es sich handelt.

### copy_files_to_dir_retry Error: [Errno 2] No such file or directory: 
* Meldung einer Funktion die von mehreren Modulen zum Kopieren von Dateien verwendet wird. Am angegebenen Pfad, z.B. ..../Transfer_Play_Out/mp3gain kann man erkennen, dass es sich um einen Fehler des mp3Gain-Watchdogs handelt. In der Regel müßte eine weitere Meldung kommen, die den Fehler eingrenzt.

### Fehler beim Kopieren nach mp3Gaining: (Dateiname)
* Möglicherweise wurde die Datei geändert während die mp3Gain-Prüfung lief oder man hat vorzeitig versucht zu kopieren oder zu löschen... 

### Webserver fuer PlayOut-Logging nicht erreichbar
* Der aktuell gespielte Titel kann nicht in die Datenbank des externen Servers übertragen werden. Die OnAir-Anzeige und die Seite "Programm" auf www.srb.fm wird nicht aktualisiert.

### Podcast-mp3-Datei in Play-Out nicht gefunden: (Dateiname)
* Die als Podcast auf den Webserver zu übertragende Datei befindet sich nicht im Play-Out-Verzeichnis. Möglicherweise liegt sie bereits im Archiv und soll erneut ausgespielt werden. Dazu muss sie aus dem Archiv in das Play-Out-Verzeichnis kopiert werden.
