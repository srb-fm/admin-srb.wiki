### Übernahme von extern produzierten News 

## Allgemein
Die Übernahme von extern produzierten Nachrichtensendungen erfolgt vollautomatisch. Es muß lediglich die Nachrichtensendung auf z.B. 12 Uhr gebucht und freigeschalten worden sein.

## Arbeitsschritte der Automation für die Bereitstellung
* Audio-Datei von ftp-Server herunterladen 
* Stille am Anfang und Ende entfernen 
* Audio komprimieren 
* Sondbed darunter mixen 
* Jingle und Closer zufügen 
* id3-Tags schreiben 
* Länge in Sendeanmeldung ändern

## Nötige Bearbeitung durch "Chef vom Dienst"
* Es muß lediglich die Sendeanmeldung gebucht und freigeschalten sein. 
* Alle vorgenannten Schritte werden durch das SRB-Tool abgearbeitet. 
* Die Mitarbeiter werden über den Erfolg der Automation per Twitter benachrichtigt.

## Einstellungen
Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
* Tool News Elias von extern laden

Der Zeitgesteuerte Aufruf des Tools ist in der crontab des Servers hinterlegt

## Benötigte Audio-Dateien
Folgende Audiodateien müssen in dem Ordner bereitstehen, der in der entspr. Einstellung angegeben wurde:
* News_ext_Automation_Bed.wav
* News_ext_Automation_Intro.wav
* News_ext_Automation_Closer.wav

