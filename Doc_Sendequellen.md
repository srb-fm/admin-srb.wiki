### Sendequellen schalten bez. blenden

## Allgemein
Die Module audio_switch_controller und audio_switch_timer steuern einen Audio-Switch via serielle Schnittstelle, der den entspr. Audio-Eingang mit dem Ausgang verbindet und so das entspr. Signal auf Sendung gibt. Aus dem Tutorial [Tut_Sendequellen](Tut_Sendequellen) wird ersichtlich wo Einstellungen vorzunehmen sind.

## Module
Die Unterschiede der beiden Module liegen in ihrer Anwendung.
 * Der Controller ist für manuelles schalten und Abfrage des Status gedacht. Er wird auf der Kommandozeile bedient
 * Der Timer erledigt die Schaltbefehle entsprechend der Daten, die von der Automation bereitgestellt werden

Beide Module müssen auf dem Server ausgeführt werden, der per serieller Schnittstelle mit dem Audio-Switch verbunden ist.

## Controller
Beim Aufruf des Controllers muß die entspr. Option in folgender Form übergeben werden:
* -h --help
* -s --status to display status
* -a --read active audio input
* -l n --level n to display level for input n
* -p n --push n to switch to input n
* -f n --fade n to fade to input n
* -g n --gain n to set gain to 0dB for input n

## Timer
Der Timer arbeitet in jeder Stunde zu drei festgelegten Zeitpunkten. (In der Regel zur vollen Stunde, 5 Minuten nach "UM" und "halb")
Dazu wird die Datenbank nach den entsprechenden Einträgen abgefragt, die durch den play_out_loader anhand der Daten der Sendeanmeldungen registriert worden sind.

## Einstellungen
Die Einstellungen sind im SRB-Intranet unter folgender Bezeichnung zu finden: 
* Tool Audioswitch

Der Zeitgesteuerte Aufruf des Timers ist in der crontab des Servers hinterlegt


