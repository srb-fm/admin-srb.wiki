### Musik-Rotation (Playlists)
## Allgemein
Grundlage ist eine Playlist, die mit Musikdateien aus dem Rotationsverzeichniss jeweils 10 Minuten vor der vollen Stunde generiert wird. Zusätzlich können alternative und Extra-Playlists generiert werden.

## Alternativ
Alternative Playlists ersetzen die Standard-Playlist vollständig

## Extra
Extra-Playlist ergänzen die Standardplaylist aus Extra-Quellen

## Einstellung generell (Einst. Musik-Rotation)
 * Hauptpfad zur mpd-db
 * Unterpfad zu Musik
 * Unterpfad zu Instrumental (Füllmusik)
 * Alternative Playlist on/off
 * Extra Playlist on/off
 * Länge der Standard/ Alternativ-Playlist
 * Länge der zusätzlichen Extra-Playlist (diese wird mit Standard, oder Alternativ gemixt)

## Einstellungen für Alternative und Extra
Jede Playlist verfügt über folgende Optionen.
 * Definition ob "extra" oder "alternate" wird in interner Bezeichnung vorgenommen:
  * PO_Rotation_alternate_fortlaufendeNr 
  * PO_Rotation_extra_fortlaufendeNr 
 * on/off
 * Gültigkeit für Wochentag: 
  *  Mo-So: 0-6 
  * 8 fuer jeden Tag
  * z.B. Tage Mi, Do, Fr: 234
 * Uhrzeit, z.B: 11-22
 * Pfad-Ordner für MPD, aus dem die Dateien gespielt werden