### Übernahme von vorproduzierten Sendungen

## Allgemein
Regelmäßig wiederkehrende Sendungen können mit diesem Tool automatisiert gebucht werden.

## Arbeitsschritte der Automation für die Übernahme
* Erstsendung der laufenden Woche gemäß den Einstellungen suchen
* Wenn gefunden: für eingestellten Intervall duplizieren
* Datum und Sendungsnummer werden anhand vorgegebener Muster aktualisiert

## Nötige Bearbeitung durch "Chef vom Dienst"
* Eventuell Audio-Datei zuordnen, abgleichen
* Bei Live-Sendungen Haken "Live" setzen (wurde durch Dublikator zurückgesetzt)
* Sendeanmeldung drucken oder weiterleiten
* Sendung freischalten

## Einstellungen
* Die Buchung erfolgt Mittwoch Morgen
* Intervalle: Wöchentlich, 14 Tage, xter Wochentag des Monats

Einstellungen sind im Admin-SRB-Intranet unter folgender Bezeichnung zu finden: 
> Einst. Play-Out Sendungs-Dublikator

Der Zeitgesteuerte Aufruf des Tools ist in der crontab des Servers hinterlegt

