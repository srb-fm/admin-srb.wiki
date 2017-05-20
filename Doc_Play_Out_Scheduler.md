### Zur Sendung vorgesehene Audio-Dateien vorbereiten
## Allgemein
Der Play-Out-Scheduler hat die Aufgabe, als Vorproduktion vorgesehene Sendungen zu ermitteln und sie für die jeweilige Ausspielungssoftware (MPD-Server/ mAirlist) z.B. in Playlisten bereitzustellen. Dazu läuft das Modul mit einer einfachen Oberfläche ständig auf dem Play-Out-Server.

## Grundsätzliche Arbeitsweise
Der Scheduler arbeitet Zeitabhängig die folgenden Aufgaben ab:
* 10 Minuten vor der vollen Stunde
 * Playlist für Musik-Rotation vorbereiten
* 2 Minuten vor der vollen Stunde
 * mpd-Datenbank updaten
* 1 Minute vor der vollen Stunde
 * mpd/mAirlist-Playlist für volle Stunde erstellen
* Zur vollen Stunde
 * Bei Verwendung von mpd: 
    * Crossfade zurücksetzen 
    * Ausblenden
    * Start des nächsten Titels 
    * Einblenden 
    * Crossfade wieder auf Voreinstellung
    * Zusätzliche Besonderheiten, die nur bei Verwendung mit mpd möglich sind, siehe unten
 
 * Bei Verwendung mAirlist werden die Playlisten per Eventsteuerung abgespielt, es sind keine weiteren Anpassungen möglich


* Zweite Sendungsstartzeit (üblicherweise 5 Minuten nach der vollen Stunde)
 * Siehe volle Stunde

* Dritte Sendungsstartzeit (üblicherweise 30 Minuten nach der vollen Stunde)
 * Siehe volle Stunde

* 15/ 31 und 45 Minuten nach der vollen Stunde
 * Magazinbeiträge in Abspielplaylist laden

* 10/ 35 und 54 Minuten nach der vollen Stunde
 * Prüfen ob wirklich abgespielt wird und volle Lautstärke eingestellt

## Vorteile gegenüber mAirlist
Siehe [Vorteile mpd](DOC_Vorteile_mpd) 