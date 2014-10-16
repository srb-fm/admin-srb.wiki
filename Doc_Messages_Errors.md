# Fehlermeldungen
Eine Zusammenfassung der wichtigsten Fehlermeldungen des Info-Systems.

### Error 001 Fehler beim Twittern [{-message-: -Status is a duplicate
* Das Infosystem stellt die Logmeldungen im Intervall von ca. 2 Minuten zur Verfügung. In seltenen Fällen kann es vorkommen, dass die letzte und die erste Meldung aufeinanderfolgender Durchläufe identisch ist. Dann wird dieser Fehler von der Twitter-API gemeldet. Tritt er nicht wieder auf, muß er nicht weiter beachtet werden.
* Wird ein solcher Fehler wiederholt gemeldet, dann handelt es sich um wiederkehrende Fehler des Sende-Systems, und man muß genauer nachschauen.

### Stream moeglicherweise down - (Statistik kann aus Icecast-Status nicht extrahiert werden) 
* Jede Stunde wird die Statistik des externen Streamservers abgefragt. Ist dieser nicht erreichbar, läuft offenbar auch kein Livestream. Es gilt den Serverstatus manuell zu prüfen. Möglicherweise war er nur kurzzeitig down. Eventuell muß der Stream auf dem internen Server neu gestartet werden.

### connect_url_2 We failed to reach a server..
* Meldung einer Funktion, die von Modulen verwendet wird, die Verbindungen zu externen Servern aufbauen. Dazu gehören z.B. OnAir-Anzeige, Programmvorschau, Podcastübertragung, Streamstatistik. In der Regel folgen darauf weitere Fehlermeldungen die erkennen lassen um welches Modul es sich handelt.
