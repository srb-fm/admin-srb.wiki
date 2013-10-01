### Wiederholung von Protokollierten Sendungen

## Allgemein
Es gibt regelmäßig Sendungen, die z.B. an den Wochenenden erstausgestrahlt und am nächsten Tag wiederholt werden. Um die Wiederholung dieser Sendungen zu vereinfachen gibt es das SRB-Tool "play_out_repeat_proto.py". Es übernimmt die meisten Aufgaben, die für die Wiederholung aus dem Audio-Protokoll nötig sind. Dei Freischaltung der Widerholungssendung muß jedoch durch einen Mitarbeiter erfolgen. Die Mitarbeiter werden über den Erfolg der Automation per Twitter benachrichtigt. Dies ist auch die Erinnerung, dass noch eine Benutzeraktion durchgeführt werden muß.

## Arbeitsschritte der Automation für die Wiederholung
* Audioprotokoll in Play-Out kopieren und umbenennen
* mp3-Datei validieren
* mp3-Gain anpassen
* id3-Tags schreiben
* Dateiname in Sendeanmeldung ändern

## Nötige Bearbeitung durch "Chef vom Dienst"
* In der Sendeverwaltung muss natürlich die Widerholung gebucht worden sein
* In der Sendeanmeldung der WH muß das Häckchen bei "WH Proto" gesetzt sein
* Vorhören und freischalten


## Einstellungen
Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
> Play-Out Vorproduktionen von extern laden

Der Zeitgesteuerte Aufruf des Tools ist in der crontab des Servers hinterlegt

