← [Projektseite](https://github.com/AndiCologne/JADE-Touch) · [Wiki-Übersicht](https://github.com/AndiCologne/JADE-Touch/wiki)

HTTP-Schnittstellen von JADE Touch, z. B. für Screenshots, Vorlesen oder Automationen.

Wie bei JADE (`/`, `/api/state`, `/api/config`, `/wifi`), dazu:

| Adresse | Methode | Zweck |
|---|---|---|
| `/screen` | GET | Aktueller Bildschirminhalt als PNG (320 × 240) |
| `/screen?p=<Seite>` | GET | Eine bestimmte Seite als PNG, z. B. `?p=rain` |
| `/api/speak` | POST | Aktuelle Seite vorlesen; mit `text=…` einen eigenen Text; während des Vorlesens: stoppen |
| `/api/breaking` | POST | Probe-Eilmeldung mit Warnton anzeigen (verschwindet nach drei Minuten); optional eigener `title=` und `text=` |
| `/api/nina` | POST | Probewarnung mit Sirene anzeigen (verschwindet nach drei Minuten) |
| `/screen?p=news1&more=1` | GET | Nachricht in der Detailansicht als PNG; bei `break` und `nina` die Textansicht, mit `&part=2` der zweite Teil |
| `/screen?p=ttt&more=1` | GET | Tic-Tac-Toe mitten im Spiel als PNG, mit `&part=2` mit Siegmeldung (nur Ansicht, der echte Spielstand bleibt) |
| `/screen?p=promi&n=2` | GET | Die dritte Person des Tages als PNG (gezählt ab 0) |
| `/screen?p=hist&n=1` | GET | „Heute vor …“: der zweite Bildschirm (Zeitraum oder Textteil, gezählt ab 0) als PNG |
| `/screen?p=break&demo=1` | GET | Eilmeldung oder (`p=nina`) Warnung mit der Probemeldung als PNG, ohne Warnton und ohne sie am Display zu zeigen |
| `/api/tune?k=3` | POST | Tic-Tac-Toe-Melodie zum Probehören: `3` Sieg, `4` Niederlage, `5` Unentschieden |
| `/api/sd?dir=/Photos` | GET | Speicherkarte: Typ, Größe, Belegung und Inhalt eines Ordners |
| `/api/photos` | GET | Fotos des Bilderrahmens und welches als Nächstes kommt |
| `/photo?f=001.jpg` | GET | Ein Foto von der Karte |
| `/api/photo` | POST | Foto hochladen (multipart, Feld `f`, Baseline-JPEG bis 4 MB), wird als nächste Nummer gespeichert |
| `/api/photo/del` | POST | Foto löschen, `f=001.jpg` |
| `/api/history` | POST | `fallback.txt` für „Heute vor …“ hochladen (multipart, Feld `f`, Zeilen `MM-DD\|Jahr\|Text`), ersetzt `/history/fallback.txt` auf der Karte erst nach vollständiger Übertragung |
| `/api/restart` | POST | JADE Touch neu starten (Einstellungen bleiben erhalten) |
| `/api/mic` | GET | Lautester Mikrofonpegel seit der letzten Abfrage in dB, Weckschwelle, Standby-Zustand (`{"l":-73,"t":-51,"s":1}`) |

Zusätzliche Felder für `/api/config`: `tts` (Adresse des optionalen Sprachdienstes, leer = Google-Stimme), `voice` (z. B. `de-DE-TanjaNeural`), `vol` (Lautstärke 0–100), `auto` (Seiten automatisch vorlesen, `1`/`0`), `fb` (Google-Stimme, wenn der Sprachdienst nicht erreichbar ist, `1`/`0`), `sby` (Standby, `1`/`0`), `cyc` (Durchläufe bis Standby, 1–10), `sens` (Mikrofon-Empfindlichkeit 0–10), `alarm` (Warnton bei Eilmeldungen, `1`/`0`), `alertRead` (Eilmeldungen und Warnungen nach dem Ton vorlesen, `1`/`0`), `rate` (Sprechtempo der Google-Stimme in Prozent, 100–150), `alarmVol` (Lautstärke von Warnton und Sirene: `0` leise, `1` mittel, `2` laut), `orient` (Ausrichtung: `0` Querformat, `1` Querformat gedreht, `2` Hochformat mit USB-C oben, `3` Hochformat mit USB-C unten), `analog` (Uhr analog, `1`/`0`), `qs` (Aktien und ETFs als JSON, `[{"n":"SAP","s":"SAP.DE"}, …]`, erst drei Aktien, dann drei ETFs), `ninaArs` (Regionalschlüssel des Kreises, 5 oder 12 Ziffern, z. B. `05315` für Köln) mit `ninaName`, `ninaAlarm` (Sirene, `1`/`0`), `ninaDwd` (Unwetterwarnungen, `1`/`0`).

Seit Firmware 1.7: `walk` (Fußweg zur Haltestelle in Minuten, 0–60, Standard 5), `buf` (Puffer in Minuten, 0–30, Standard 1), `aqPlace` (Name des Orts für die Luftqualität), `aqLat` und `aqLon` (Koordinaten für die Luftqualität, Komma oder Punkt, Standard 50,94 / 6,96), `aqLed` (LED in Ampelfarbe, `1`/`0`). Die Seiten heißen `hist` (Heute vor 25 / 50 / 100 Jahren) und `air` (Luftqualität), z. B. `p_air=0` oder `t_hist=10` (Anzeigedauer pro Zeitraum). Alle Einstellungen speichert JADE Touch als JSON im Flash (Preferences/NVS, Namensraum `jade`, Schlüssel `cfg`), auch die Uhr-Art (`analog`), die man am Display durch Antippen der Uhr wechselt.

```bash
curl -d 'text=Der Kaffee ist fertig.' http://jade-touch.local/api/speak
```
