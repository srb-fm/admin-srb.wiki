### Audio-Protokoll archivieren

## Allgemein
Dieses Script archiviert die rechtlich geforderten Sendemitschnitte. Ist die gesetzliche Aufbewahrungsfrist abgelaufen, werden sie gelöscht. Außerdem löscht dieses Script alte Log-Dateien des Action und Errortracking-Systems in der Datenbank.

## Arbeitsschritte der Automation für die Bereitstellung
* Konfiguration aus Einstellungen holen
* Audio-Dateien von Recorder-Rechner auf Fileserver kopieren
* Alte Protokoll-Dateien auf Fileserver löschen
* Alte Dateien auf Recorder-Rechner löschen
* Überprüfen ob auch alle Dateien, auch vom Vortrag kopiert wurden
* Alte Log-Daten in DB löschen (Status- und Errror-Meldungen aller Scripts)

## Nötige Bearbeitung durch "Chef vom Dienst"
* Bei längerem Rechner-Ausfall muß gegebenenfalls die Volltändigkeit manuell geprüft werden.
* Alle vorgenannten Schritte werden durch das SRB-Tool abgearbeitet. 
* Die Mitarbeiter werden über den Erfolg der Automation per Twitter benachrichtigt.

## Einstellungen
Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
> Einst. Play-Out Protokoll

* Der Zeitgesteuerte Aufruf des Tools ist in der crontab des Servers hinterlegt


