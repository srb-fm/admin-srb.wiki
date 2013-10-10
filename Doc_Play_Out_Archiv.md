### Gesendete Audio-Dateien archivieren

## Allgemein
Die gesendeten VP's werden nur für einen bestimmten Zeitraum im sog. Play-Out-Verzeichnis vorgehalten. Danach werden sie in ein Archiv mit entsprechenden Jahres-Ordnern kopiert.

## Arbeitsschritte der Automation für die Archivierung
* Konfiguration aus Einstellungen holen
* Dateien von Play-Out nach Archiv kopieren
* Dateien in Play-Out löschen

## Nötige Bearbeitung durch "Chef vom Dienst"
* Alle vorgenannten Schritte werden durch das SRB-Tool abgearbeitet. 
* Die Mitarbeiter werden über den Erfolg der Automation per Twitter benachrichtigt.

## Einstellungen
Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
> Einst. Play-Out Archivierung

* Der Zeitgesteuerte Aufruf des Tools ist in der crontab des Servers hinterlegt
* Wurden für das jeweilige Jahr bei 7 Durchläufen keine Dateien zum Archivieren gefunden, wird sie für drei oder viermal ausgesetzt (übersprungen), gleiches gilt für's Löschen auf dem Play-Out-Server
* Sender-Jingles (interne Kennung Jingle Nr. 05) werden zwar archiviert, aber nicht auf Play-Out gelöscht

