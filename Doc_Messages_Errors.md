# Fehlermeldungen
Eine Zusammenfassung der wichtigsten Fehlermeldungen des Info-Systems.

### Error 001 Fehler beim Twittern [{-message-: -Status is a duplicate
* Das Infosystem stellt die Logmeldungen im Intervall von ca. 2 Minuten zur Verfügung. In seltenen Fällen kann es vorkommen, dass die letzte und die erste Meldung aufeinanderfolgender Durchläufe identisch ist. Dann wird dieser Fehler von der Twitter-API gemeldet. Tritt er nicht wieder auf, muß er nicht weiter beachtet werden.
* Wird ein solcher Fehler wiederholt gemeldet, dann handelt es sich um wiederkehrende Fehler des Sende-Systems, und man muß genauer nachschauen.
