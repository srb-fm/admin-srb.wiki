## Vorteile von mpd gegenüber mAirlist
* Das Play-Out wird nach einem Neustart an der Stelle der Audiodatei fortgesetzt an der das System beeendet wurde. (Z.B bei dem Fall eines, sehr seltenen, Totalcrashes des Play-Out-Servers)
* Bei Buchungsfehlern kann per mpd-Client in der abgespielten Audiodatei gespult werden
* Bei Stream-Übernahmen über mehrere Stunden wird der Stream nicht unterbrochen
* Bei Überhang von wenigen Sekunden eines gerade gespielten Titels zur vollen Stunde wird der Titel nicht vorzeitig ausgeblendet
* Keine abgehackten Reste der vorhergehenden Sendung bei automatischen Livemitschnitten für Wiederholungen
* Dynamische Überblendungen, die z.B. zur vollen Stunde (Infotime) oder beim Beginn von VP's anders eingestellt werden als bei der Aufeinanderfolge von Musiktiteln
* Regelmäßige automatische Kontrolle des Ausganspegelreglers (Verhinderung von Stille)
* Bei kurzfristigen Änderungen kein Remotezugriff auf mAirlist-Rechner nötig. Durch mpd-Clients ist die Änderung der Playlist sogar vom Smartphone aus möglich
* Kurzfristige Verwendung neuer Titel, da mpd-Datenbank stündlich aktualisiert wird
* Direkte Anbindung an admin-srb. Bei Fehlern in der Sendebuchung können durch admin-srb Korrekturen vorgenommen werden, die so mit mAirlist unmöglich bzw. schwer zu realisieren sind
* Durch die Verwendung von Extra- und Alternativen Musik-Playlisten ist die einfache und schnelle Änderung des Pools der Musikdateien duch einfaches Hineinkopieren neuer Titel scheller und ohne expliziten Zugriff auf den Play-Out-Server realisierbar
* Leerlauf lässt sich durch direkte Kontrolle des mpd-Servers besser verhindern
* In Verbindung mit JACK Verwendung von Audio-Effektgeräten möglich, z.B. Kompressoren, Limiter um Hub-Überschreitungen zu verhindern