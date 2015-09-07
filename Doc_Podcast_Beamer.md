### Gesendete Audio-Dateien aals Podcast bereitstellen

## Allgemein
Dieses Script ermittelt welche Sendungen als Podcast auf dem Webserver [www.srb.fm](http://www.srb.fm/podcast/) zur Verfügung gestellt werden sollen und übeträgt die mp3-Dateien dorthin.

## Arbeitsschritte der Automation für die Archivierung
* Konfiguration aus Einstellungen holen
* Sendungen aus Datenbank ermitteln
* Daten aufbereiten (z.B. Umlaute in Lateinische Buchstaben wandeln)
* mp3-Dateien mit geringerer Bitrate recodieren
* mp3-Dateien per ftp auf Webserver übertragen
* dircaster.php erzeugt auf dem Webserver den RSS-Feed
* Auf dem Webserver alte Dateien löschen, wenn Anzahl in Einstellungen überschritten

## Nötige Bearbeitung durch "Chef vom Dienst"
* Alle vorgenannten Schritte werden durch das SRB-Tool abgearbeitet.
* Jede Sendung, die in der Sendeanmeldung einen Haken bei *Podcast* bekommt, wird recodiert und übertragen 
* Die Mitarbeiter werden über den Erfolg der Automation per Twitter benachrichtigt.

## Einstellungen
Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
* Tool Podcast Webseite
* Server Tools extern
* Server Name etc.
* Server Pfade (wird automatsch gewählt)

Der Zeitgesteuerte Aufruf des Tools ist in der crontab des Servers hinterlegt

## Besonderheit
Wird eine Original-mp3-Datei geändert, die schon hochgeladen wurde, wird sie automatisch nicht erneut übertragen! Um eine solche Datei erneut übertragen zu lassen, muss die Podcastdatei manuel (per ftp) auf dem Server gelöscht werden.
