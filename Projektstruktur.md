← [Projektseite](https://github.com/AndiCologne/JADE-Touch) · [Wiki-Übersicht](https://github.com/AndiCologne/JADE-Touch/wiki)

Welche Datei im Repository wofür da ist.

```
JADE-Touch/
├── JADE_Touch/          Sketch (der Ordner muss so heißen wie die .ino-Datei)
│   ├── JADE_Touch.ino   Firmware: Seiten, Touch, Vorlesen, Standby, Eilmeldungen, Datenabruf, Webserver
│   ├── web.h            Weboberfläche
│   ├── jokes.h          Witze für den Witz des Tages
│   ├── quotes.h         Zitate für das Zitat des Tages
│   ├── promis.h         Geburtstage bekannter Menschen (erzeugt von tools/promis.py)
│   ├── tunes.h          Tic-Tac-Toe-Melodien
│   ├── types.h          Datenstrukturen
│   ├── es8311.*         Treiber für den Audio-Codec (Espressif, angepasst)
│   └── secrets.h        OTA-Passwort, nur lokal (nicht im Repository)
├── build.sh             kompilieren, per USB hochladen oder per WLAN aktualisieren
├── tools/
│   ├── promis.py        erzeugt promis.h aus Wikipedia und Wikidata
│   └── build_history.py erzeugt history/fallback.txt für „Heute vor …“ (auf die Speicherkarte kopieren)
├── gehaeuse/            3D-Druck-Gehäuse (Bambu Studio, CC BY-SA 4.0) und Renderings
├── sprachdienst/
│   ├── jade_tts.py        Sprachdienst (Text → WAV)
│   ├── jade-tts.service   systemd-Unit
│   └── requirements.txt
└── docs/bilder/         Bilder für die README
```
