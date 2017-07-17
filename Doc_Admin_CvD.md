Hauptarbeitsmittel zur Qualitätskontrolle für den CvD ist das Info- und Fehlermeldungssystem von Admin-SRB. Es ermöglicht in Sekunden einen umfassenden Überblick über Abläufe und eventuelle Unregelmäßigkeiten in der Sendeautomation.

## Info- und Fehlermeldungssystem via Twitter

Das Info-System kann mit einer beliebigen Twitter-App auf dem Handy genutzt werden. Dieses System meldet nur einen Bruchteil der Vorgänge, die im Hintergrund ablaufen.

![Twitter App](img/admin-srb-twitter-app-messages.png)

## Ausführliche Meldungen

Die ausführlichen Meldungen, die bei grösseren Fehlern herangezogen werden müssen, sind im Admin-SRB-Intra unter [Weitere/Admin/3 Schaltflächen] getrennt nach Fehlern und Statusmeldungen einsehbar.

![Schaltflächen für Logs](img/admin-srb-intra-logs_buttons.png)

## Statuscheck

Aber die Informationen und Fehler des "reduzierten" Infosystems via Twitter (Screenshot hier nicht von Handy-App sondern von Tweetdeck am PC) reichen für die tägliche Arbeit meistens völlig aus. Ein Check der Meldungen der letzten Stunde oder Stunden dauert nur wenige Sekunden. Man erhält damit einen wesentlich umfassenderen Überblick über das System als beim "Reinhören" ins UKW-Signal über eine oder mehrere Stunden. Teilweise können Fehler ermittelt werden bevor sie tatsächliche Sendefehler verursachen.

![Tweetdeck](img/admin-srb-tweet.png)

## Meldungen, gruppiert nach verschiedenen Kriterien

Der sog. [Log-Tweeter](https://github.com/srb-fm/admin-srb/wiki/Doc_Log_Tweeter) sorgt dafür, dass die Status- und Fehlermeldungen auf die in Admin-SRB hinterlegten Twitteraccounts gesendet werden. Der jeweilige CvD "folgt" dazu dem Twitteraccount, der mit Admin-SRB verknüpft ist (Im Sinne eines Twitter Followers). Damit erhält der CvD die Statusmeldungen. Um auch die Fehlermeldungen zu erhalten, muss der Twitter-Account des jeweiligen CvD in den Einstellungen von Admin-SRB hinterlegt sein.

**Statusmeldungen** erscheinen in der Twitter Timeline als normale Tweets (Twitter Follow von Admin-SRB, siehe Bild 1 oben)

 * [Regelmäßige Statusmeldungen](https://github.com/srb-fm/admin-srb/wiki/Doc_Messages_common_periodically)
 * [Unregelmäßige Statusmeldungen](https://github.com/srb-fm/admin-srb/wiki/Doc_Messages_common)

**Fehlermeldungen** werden  als Twitter Messages versandt (Twitter Messages an Twitter Account des CvD, siehe Bild 3, Spalte 2)

 * [Fehlermeldungen](https://github.com/srb-fm/admin-srb/wiki/Doc_Messages_Errors)