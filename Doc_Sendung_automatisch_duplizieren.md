### Übernahme von vorproduzierten Sendungen

## Allgemein
Wöchentlich wiederkehrende Sendungen können mit diesem Tool automatisiert gebucht werden.

## Arbeitsschritte der Automation für die Übernahme
* Erstsendung der laufenden Woche gemäß den Einstellungen suchen
* Wenn gefunden: für kommende Woche duplizieren
* Datum und Sendungsnummer werden anhand vorgegebener Muster aktualisiert

## Nötige Bearbeitung durch "Chef vom Dienst"
* Eventuell Audio-Datei zuordnen, abgleichen
* Sendeanmeldung drucken oder weiterleiten
* Sendung freischalten



## Einstellungen
* Die Buchung erfolgt Mittwochs Nacht
* Es ist bisher nur für wöchentlich wiederkehrende Sendungen vorgesehen

Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
> Einst. Play-Out Sendungs-Dublikator

Der Zeitgesteuerte Aufruf des Tools ist in der crontab des Servers hinterlegt

