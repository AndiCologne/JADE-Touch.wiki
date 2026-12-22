← [Projektseite](https://github.com/AndiCologne/JADE-Touch) · [Wiki-Übersicht](https://github.com/AndiCologne/JADE-Touch/wiki)

Firmware selbst bauen und aufspielen.

Getestet mit `arduino-cli` 1.6 auf einem Raspberry Pi 5.

**0. Repository holen**

```bash
git clone https://github.com/AndiCologne/JADE-Touch.git
cd JADE-Touch
```

**1. ESP32-Unterstützung installieren**

```bash
arduino-cli config add board_manager.additional_urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core update-index
arduino-cli core install esp32:esp32@3.3.13
```

Getestet mit Core 3.3.13. Die Version 4.0 ist noch nicht getestet.

**2. Bibliotheken installieren**

```bash
arduino-cli lib install LovyanGFX U8g2 WiFiManager ArduinoJson
```

Getestete Versionen: LovyanGFX 1.3.0, U8g2 2.36 (nur für die Schriften), WiFiManager 2.0.17, ArduinoJson 7.4. Der Treiber für den Audio-Codec (`es8311.cpp`, Apache-2.0, von Espressif) liegt im Sketch-Ordner. Er ist so angepasst, dass er über `Wire` spricht. Der Originaltreiber aus den Freenove-Beispielen bringt das Board mit Core 3.x in eine Neustart-Schleife („CONFLICT! driver_ng“).

**3. Passwort für Updates per WLAN** (optional): `JADE_Touch/secrets.h` anlegen:

```c
#pragma once
#define OTA_PASSWORD "ein-langes-zufälliges-passwort"
```

**4. Kompilieren und per USB hochladen**

```bash
FQBN="esp32:esp32:esp32s3:CDCOnBoot=cdc,FlashSize=16M,PartitionScheme=app3M_fat9M_16MB,PSRAM=opi"
arduino-cli compile --fqbn "$FQBN" --upload -p /dev/ttyACM0 JADE_Touch
```

Das Board meldet sich über seine eingebaute USB-Schnittstelle, unter Linux als `/dev/ttyACM0`, auf dem Mac als `/dev/cu.usbmodem…`. Klappt das Hochladen nicht, die Taste BOOT gedrückt halten und kurz RESET drücken.

**5. Weitere Updates per WLAN**

```bash
arduino-cli compile --fqbn "$FQBN" --output-dir build JADE_Touch
python3 ~/.arduino15/packages/esp32/hardware/esp32/3.3.13/tools/espota.py \
  -i jade-touch.local -a "DEIN-OTA-PASSWORT" -f build/JADE_Touch.ino.bin
```

**Kurz mit `build.sh`:** Das Skript im Hauptordner erledigt Schritt 4 und 5: `./build.sh` kompiliert nach `build/`, `./build.sh usb` lädt per USB hoch (`PORT=/dev/cu.usbmodem… ./build.sh usb` auf dem Mac), `./build.sh ota` aktualisiert per WLAN mit dem Passwort aus `secrets.h` (anderer Name: `HOST=192.168.178.42 ./build.sh ota`). Vorher startet es das Display über `/api/restart` neu und wartet, bis es wieder antwortet: Nach Stunden Laufzeit ist der interne Speicher zersplittert, und das Update bricht sonst mit „Broken pipe“ ab. Bricht es trotzdem ab, folgt automatisch ein zweiter Versuch nach erneutem Neustart. `NORESTART=1` lässt den Neustart weg. Am Ende meldet das Skript die laufende Version. Antwortet `jade-touch.local` nicht (mDNS ist manchmal träge), nimmt es nach einigen Versuchen die IP-Adresse des letzten Updates aus `build/.host`. Ohne `secrets.h` bricht `ota` ab, weil die neue Firmware sonst kein Passwort hätte.

**Speicherkarte (optional):** Für „Heute vor 25 / 50 / 100 Jahren“ ohne Internet `python3 tools/build_history.py` ausführen und die Datei hochladen: `curl -F f=@history/fallback.txt http://jade-touch.local/api/history` (oder `history/fallback.txt` direkt in den Ordner `history` der Karte kopieren), siehe [README](https://github.com/AndiCologne/JADE-Touch#speicherkarte-für-heute-vor-).

Danach geht es mit der [Ersten Einrichtung](https://github.com/AndiCologne/JADE-Touch#erste-einrichtung) weiter.
