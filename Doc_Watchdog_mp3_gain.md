### Überwachung mp3-Gain-Ordner

## Allgemein
Dieses Script ueberwacht ein Verzeichnis
und bearbeitet enthaltene mp3-Dateien
mit dem Tool mp3Gain.
Danach wird die Audio-Datei aus dem Verzeichnis
in ein anderes verschoben.

## Arbeitsschritte der Automation für die Archivierung
* Konfiguration aus Einstellungen holen
* Ordner prüfen
* Vorhandene mp3-Dateien mit mp3gain bearbeiten
* Bearbeitete Dateien in einen andere Ordner verschieben

## Nötige Bearbeitung durch "Chef vom Dienst"
* Die Mitarbeiter werden über den Erfolg der Automation per Twitter benachrichtigt.
* Audio kontrollhören und in Play-Out bereitstellen.

## Einstellungen
Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
> Einst. Watch-Dog mp3gain

* Der Zeitgesteuerte Aufruf des Tools ist in der crontab des Servers hinterlegt
