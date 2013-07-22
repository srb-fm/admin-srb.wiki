### BackUp von Media-Dateien und Datenbank

**Zur Datensicherung gehört:**
* 1. Sicherung der Datenbank durch Firebird-Scripte
* 2. Sicherung von Medien-Dateien (Audios) aus Play-Out und Archiv


**1. Datenbanksicherung**
* Die Datenbank wird mittels firebird gback-script täglich und wöchentlich in unterschiedliche Ziele gesichert.

**2. Mediasicherung**
* Die Sicherung der Mediendateien erfolgt täglich für die Audios auf dem Play-Out-Server getrennt nach Infotime und normalen Sendungen.
* Die Sicherung des Mediarchivs erfolgt wöchentlich ebenfalls getrennt nach Infotime und normaler Sendung.

Alle Backupscripte werden per chronjob erledigt. Die Datenbanksicherungsscripte benötigen spezielle Benutzerrechte.
