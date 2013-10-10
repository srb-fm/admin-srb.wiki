### Gesendete Titel loggen

## Allgemein
Dieses Script registriert ausgespielte Beitraege in der Datenbank
und uebertraegt sie auf den Webserver.
Dort koennen die  zur Anzeige des aktuellen Beitrags/Titels
und fuer Playlisten genutzt werden.

## Arbeitsschritte der Automation für die Archivierung
* Konfiguration aus Einstellungen holen
* Form aufrufen und im Intervall Metadaten der Beitraege/Titel
ermitteln und in den DBs speichern
* Pruefen ob Quelle Aussenuebertragung, VP oder Studios
* Daten aus Logfiles oder db ermitteln
* Logging in db
* Upload auf Webserver

## Nötige Bearbeitung durch "Chef vom Dienst"
* Alle vorgenannten Schritte werden durch das SRB-Tool abgearbeitet. 
* Bei Nichterreichbarkeit des Webservers werden Mitarbeiter per Twitter benachrichtigt.

## Einstellungen
Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
> Einst. Play-Out Logging

* Das Script läuft mit einer graphischen Oberfläche ständig.

