* Datei-Pfade
### Allgemein
Die Datei-Pfade verweisen teilweise auf die gleichen Ziele, aber aus unterschiedlichen Quellen. Die unterschiedlichen Quellen sind z.B. 
* Server-Pfade auf normaler Dateiebene
* Server-Pfade auf normaler Dateiebene aber mit anderen Berechtigungen
* Web-Server-Pfade aus "PHP-Sicht"
* Pfade vom Hauptserver oder Play-Out bzw. Streamserver

### Pfade
Sammlung a

Dateiebene via home-path:
* 1 Play_Out_Infotime
* 2 Play_Out_Sendung
* 3 Play_Out_Layout
* 4 Play_Out_Rotation

Dateiebene via mnt:
* 5 Play_Out_Infotime
* 6 Play_Out_Sendung
* 7 Play_Out_Layout
* 8 Play_Out_Rotation
* 9 Archiv_HF_Infotime
* 10 Archiv_HF_Sendung
* 11 Play_Out_Layout/SRB_Jingles
* 12 Play_Out_Layout/SRB_Zeitansage

Sammlung b

Dateiebene via home-path:
* 1 stream_audio_prot
* 2 media_archiv/HF_Archiv_Protokoll
* 3 media_produktion/Transfer_Play_Out/mp3gain_check
* 4 media_produktion/Transfer_Play_Out

Dateiebene via mnt:
* 5 Data_Produktion/Dropbox

Dateiebene via Webserver:
* 6 Play_Out_Infotime
* 7 Play_Out_Sendung
* 8 Archiv_HF_Infotime
* 9 Archiv_HF_Sendung

Dateiebene via mnt:
* 10 Play_Out_Server/Play_Out_Uebernahmen

Dateiebene via Webserver:
* 11 Play_Out_Uebernahmen

### Zuweisung im Quellcode
#### Ermittelung von Server A oder B
Entweder durch Prüfung in den Einstellungen:
* ac.server_active == "A"

Oder durch Prüfung auf welchen Server Tool oder Intra läuft:
* ac.app_homepath = "/home/" + socket.gethostname()
* $tbl_row_config_serv->USER_SP_PARAM_3 == $_SERVER['SERVER_NAME']
* $tbl_row_config_serv->USER_SP_PARAM_4 == $_SERVER['SERVER_NAME']

#### Verwendung Pfade Server A oder B
Pfadzuweisungs-Variable in Intra:
* $tbl_row_config_A->USER_SP_PARAM_N
* $tbl_row_config_B->USER_SP_PARAM_N

Pfadzuweisungs-Variable in Tools:
* db.ac_config_servpath_a[n]
* db.ac_config_servpath_b[n]