← [Projektseite](https://github.com/AndiCologne/JADE-Touch) · [Wiki-Übersicht](https://github.com/AndiCologne/JADE-Touch/wiki)

> **Nicht nötig für den normalen Betrieb.** JADE Touch spricht von Haus aus mit der Stimme von Google Translate, die es direkt aus dem Internet lädt. Dafür braucht es nur das WLAN, kein weiteres Gerät, kein Konto und keine Einrichtung. Diese Seite ist nur für Bastler, die zusätzlich einen eigenen Rechner im Heimnetz (z. B. einen Raspberry Pi) betreiben und eine andere Stimme möchten.

Der optionale JADE-Sprachdienst liefert natürlicher klingende Stimmen über einen kleinen Dienst im Heimnetz.

Wer eine natürlicher klingende Stimme möchte, kann einen kleinen Dienst im Heimnetz betreiben (`sprachdienst/jade_tts.py`) und seine Adresse eintragen. Die Weboberfläche hat dafür kein Feld, eingetragen wird über die Schnittstelle:

```bash
curl -d 'tts=http://raspberrypi.local:8765' -d 'voice=de-DE-TanjaNeural' -d 'fb=1' http://jade-touch.local/api/config
curl -d 'tts=' http://jade-touch.local/api/config   # wieder abschalten, zurück zur Google-Stimme
```

`fb=1` schaltet die **Ausweichstimme** ein: Ist der Sprachdienst nicht erreichbar, spricht die Google-Stimme, auf dem Display erscheint kurz „Ausweichstimme aktiv“, und JADE Touch fragt den Sprachdienst eine Minute lang nicht mehr. JADE Touch schickt ihm den Text der Seite und bekommt eine fertige WAV-Datei zurück (44,1 kHz, 16 Bit, mono). Die lädt es in den PSRAM und spielt sie ab.

Für die Stimmen nutzt der Dienst die Neural-Stimmen von Microsoft Edge über die Bibliothek [edge-tts](https://github.com/rany2/edge-tts). Das ist kostenlos und braucht keinen Schlüssel, aber eine Internetverbindung. Zu Microsoft geht nur der vorgelesene Text. Zur Auswahl stehen (Wert für `voice`):

| Stimme | |
|---|---|
| Tanja | Deutsch (Deutschland), Standard |
| Ava, Emma | mehrsprachig, sehr natürlich, sprechen auch Deutsch |
| Ingrid, Leni | Deutsch aus Österreich bzw. der Schweiz |

**Installation auf einem Raspberry Pi** (oder einem anderen Linux-Rechner mit Python 3 und ffmpeg):

```bash
sudo apt install ffmpeg python3-venv
mkdir -p ~/jade-tts && cp sprachdienst/* ~/jade-tts/
python3 -m venv ~/jade-tts/venv
~/jade-tts/venv/bin/pip install -r ~/jade-tts/requirements.txt
~/jade-tts/venv/bin/python ~/jade-tts/jade_tts.py     # Test, läuft auf Port 8765
```

Testen im Browser: `http://<rechner>:8765/tts?text=Hallo` spielt eine WAV-Datei ab.

Damit der Dienst nach jedem Neustart automatisch läuft, gibt es eine systemd-Unit. Sie geht vom Benutzer `pi` und dem Ordner `~/jade-tts` aus. Bei einem anderen Benutzer passt du `User=` und die Pfade in der Datei an.

```bash
sudo cp ~/jade-tts/jade-tts.service /etc/systemd/system/
sudo systemctl enable --now jade-tts
```

Der Dienst hält die letzten 40 Ansagen im Speicher, Wiederholungen kommen deshalb sofort. Eine neue Ansage dauert etwa 2 bis 4 Sekunden.
