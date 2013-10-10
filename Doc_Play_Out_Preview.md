### Proramm-Vorschau bereitstellen

## Allgemein
Dieses Script ermittelt vorgesehene Sendungen und überträgt sie in die Web-Datenbank. Dort werden diese Datensätze zur Programmvorschau angezeigt, z.B. 
[www.srb.fm](http://www.srb.fm/mobile/)

## Arbeitsschritte der Automation für die Bereitstellung
* Konfiguration aus Einstellungen holen
* Sendungen aus Datenbank ermitteln
* Daten aufbereiten (z.B. Umlaute in html-Entities wandeln)
* Daten an Webscript übergeben
* Daten in Web-Datenbank schreiben

## Nötige Bearbeitung durch "Chef vom Dienst"
* Es müssen lediglich die Sendeanmeldungen gebucht und freigeschalten sein. 
* Alle vorgenannten Schritte werden durch das SRB-Tool abgearbeitet. 
* Die Mitarbeiter werden über den Erfolg der Automation per Twitter benachrichtigt.

## Einstellungen
Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
> Einst. News von extern laden

* Kontrolling Intranet: ADMIN-SRB: Play-Out Action: Play_Out_Preview_Web
* Errotracking Intranet: ADMIN-SRB: Play-Out Error: Play_Out_Preview_Web
* Der Zeitgesteuerte Aufruf des Tools ist in der crontab des Servers hinterlegt

## Eigenschaften/ Besonderheiten
* Es werden nur "normale" Sendungen berücksichtigt, keine Infotime und Magazinsendungen 

