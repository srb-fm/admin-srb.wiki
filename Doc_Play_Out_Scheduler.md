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
* Bei kurzfristigen Änderungen kein Remotezugriff auf mAirlist-Rechner nötig. Durch mpd-Clients ist die Änderung der Playlist sogar vom Smartphone aus möglich
* Abfrage des Status und Übernahme von Fehlern in das Logging-System von admin-srb einfacher
* Kurzfristige Verwendung neuer Titel, da Datenbank durch den Scheduler bzw. mpd-Clients updatebar ist
* Direkte Anbindung an admin-srb. Bei Fehlern in der Sendebuchung können durch admin-srb Korrekturen vorgenommen werden, die so mit mAirlist unmöglich bzw. schwer zu realisieren sind
* Bei Buchungsfehlern kann per mpd-Client in der agespielten Audiodatei gespult werden
* Bei Stream-Übernahmen über mehrere Stunden wird der Stream nicht unterbrochen
* Bei Überhang von wenigen Sekunden eines gerade gespielten Titels zur vollen Stunde wird der Titel nicht vorzeitig ausgeblendet
* Für den Fall eines, sehr seltenen, Totalcrashes des Play-Out-Servers, wird das Play-Out nach dem Neustart an der Stelle des Absturzes fortgesetzt.
* Durch die Verwendung von Extra- und Alternativen Musik-Playlisten ist die einfache und schnelle Änderung des Pools der Musikdateien duch einfaches Hineinkopieren neuer Titel scheller und ohne expliziten Zugriff auf den Play-Out-Server realisierbar
* Leerlauf lässt sich durch direktere Kontrolle des mpd-Servers besser verhindern
