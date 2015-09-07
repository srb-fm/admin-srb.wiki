### Sendung von Audio-Protokoll der Erstsendung wiederholen

## Allgemein
Dieses Script stellt das Audio-Protokoll
der Erstausstrahlung fuer Wiederholungssendungen (mp3-Dateien) bereit.

## Arbeitsschritte der Automation für die Archivierung
* Konfiguration aus Einstellungen holen
* Sendungen die vom Protokoll wiederholt werden sollen suchen 
* Audio-Protokoll in Play-Out-Verzeichnis kopieren
* Audio-Protokoll mit mp3-validate bearbeiten
* Audio-Protokoll mit mp3-gain bearbeiten
* Audio-Protokoll mit mp3-tag bearbeiten
* Audio-Protokoll umbenennen
* Sendeanmeldung aktualisieren

## Nötige Bearbeitung durch "Chef vom Dienst"
* Sendung (WH) entsprechend als "WH Proto" markieren
* Über bearbeitete Audios wird per Twitter informiert
* Falls noch nicht freigeschalten, kann dies nun erfolgen
* Kontrollhören

## Einstellungen
Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
* Tool Play-Out Vorproduktionen von extern laden
* Tool Play-Out Protokoll
* Server Tools extern
* Server Name etc.
* Server Pfade (wird automatsch gewählt)


Der Zeitgesteuerte Aufruf des Tools ist in der crontab des Servers hinterlegt
