# Entwicklung / Development

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Aufbau des Repositorys

| Datei / Ordner | Inhalt |
|---|---|
| `WetterCubePlus.ino` | Hauptprogramm (WLAN, Datenabruf, UI-Befüllung, Web-Oberfläche, Rechner, Spiel) |
| `webui_html.h` | HTML der Web-Oberfläche und des Einrichtungsportals |
| `build_opt.h` | Compiler-Schalter (`-Os`, `LV_COLOR_16_SWAP`, `LV_MEM_SIZE`, `LV_MEM_PSRAM`) |
| `lv_conf.h.example` | LVGL-Konfiguration (als `lv_conf.h` in den Arduino-`libraries`-Ordner kopieren) |
| `partitions.csv` | eigene Partitionstabelle (2× 4 MB App, Rest SPIFFS) |
| `src/ui/` | **PicoPixel**-Export der Oberfläche (LVGL 8) |
| `WetterAmpel/` | Firmware des ESP32-C3-Zusatzgeräts |
| `docs/` | GitHub Pages: Web-Installer, `version.json`, `manifest.json`, `firmware/*.bin` |
| `screenshots/` | Fotos für die README und dieses Wiki |
| `bump_version.sh`, `deploy_ui.sh` | Hilfsskripte (siehe unten) |
| `CHANGELOG.md` / `CHANGELOG.en.md`, `DEVLOG.md` | Änderungen (zweisprachig) und Entwicklungs-Tagebuch |

### Bauen

**Arduino IDE:** Board *ESP32S3 Dev Module*, PSRAM *OPI PSRAM*, Flash Size *16 MB*, Partition Scheme *Custom*. Bibliotheken: LovyanGFX (≥ 1.2), LVGL 8.3.x, ArduinoJson. Zusätzlich `lv_conf.h` bereitstellen (siehe Abschnitt „Manuelle Installation“ in der [README](https://github.com/JPPeterson-lab/WetterCubePlus#readme)).

**Kommandozeile:**

```bash
arduino-cli compile --fqbn "esp32:esp32:esp32s3:PSRAM=opi,FlashSize=16M,PartitionScheme=custom,UploadSpeed=921600" .
```

Ohne diese Optionen meldet der Compiler fälschlich „Sketch zu groß“, weil dann die Standard-Partitionstabelle gilt.

> **Cache-Falle:** Nach jeder Änderung an `build_opt.h` den Arduino-Sketch-Cache leeren (`~/Library/Caches/arduino/sketches/…`) und die IDE neu starten, sonst werden die neuen Schalter nicht übernommen.
>
> **Doppelte Dateien:** Liegt die Arduino-Bibliothek in einem iCloud-Ordner, entstehen manchmal Konfliktkopien wie `datei 3.c`. Sie führen zu „multiple definition“-Fehlern beim Linken und müssen gelöscht werden.

### Speicher

| Speicher | Verwendung |
|---|---|
| **Interner RAM** (ca. 320 KB nutzbar) | Variablen, Heap (WLAN, HTTPS/TLS braucht ca. 40–50 KB), Stacks |
| **PSRAM** (8 MB, langsamer) | **LVGL-Speicher** (`-DLV_MEM_PSRAM`), Zeichenpuffer, Radarbild, Spielfeld, große Downloads |
| **Flash** (16 MB) | Programm, Icons, Schriften, Einstellungen (NVS) |

Der LVGL-Speicher liegt seit v1.3.0 im PSRAM. Das gab dem internen Heap etwa 130 KB zurück (tiefster Heap-Stand von 25 KB auf ca. 157 KB). Mit `LV_MEM_PSRAM` liefert `lv_mem_monitor()` keine Werte, der Sketch nutzt dann den freien PSRAM.

**Partitionen (16 MB Flash):**

| Partition | Größe | Zweck |
|---|---|---|
| `nvs` | 20 KB | Einstellungen (WLAN, Helligkeit, Bestenliste …), bleibt bei Updates erhalten |
| `otadata` | 8 KB | merkt sich den aktiven App-Slot |
| `app0`, `app1` | je 4 MB | zwei Firmware-Plätze: das Update wird in den jeweils anderen geschrieben, dann wird umgeschaltet |
| `spiffs` | ca. 8 MB | reserviert, im Code **nicht genutzt** |

Die Firmware belegt aktuell ca. 2,8 MB; im 4-MB-Slot bleiben rund 1,4 MB frei. **Icons** werden daher als **128×128** angelegt (ein 256er-Icon kostet 196 KB, ein 128er 49 KB). Die Partitionstabelle lässt sich nicht per Update ändern, nur per USB oder Web-Installer.

### Oberfläche mit PicoPixel

1. In PicoPixel nach `src/ui/` exportieren.
2. **`./deploy_ui.sh`** ausführen. Das Skript passt den Export an (LVGL-Include, Bilddateien `.c` → `.inc`, Farbfix 0xff, `FADE_IN` → `NONE` gegen einen Absturz, Sonderzeichen `²`) und prüft, ob alle vom Sketch verwendeten Objekte noch existieren.
3. Nach jedem Export prüfen: PicoPixel **nummeriert Button-Namen gelegentlich neu**; die Verdrahtung (`REG_CB`) im Sketch muss zu den Namen passen.
4. Icons: neue Bilder als 128×128 hochladen und mit 83×83 anlegen; PicoPixel rechnet den Zoom aus Widget- und Bildgröße selbst. Zur Laufzeit gesetzte Icons brauchen einen eigenen Zoom (`setWetterIcon()` im Sketch).

### Release-Ablauf

1. `bash bump_version.sh X.Y.Z` setzt die Version überall (Firmware, `version.json`, `manifest.json`, Webseite, README-Badges).
2. `CHANGELOG.md` **und** `CHANGELOG.en.md` ergänzen, außerdem `DEVLOG.md`.
3. In der Arduino IDE **Sketch → Export Compiled Binary**; die `firmware.bin` muss in `docs/firmware/` liegen.
4. `bash bump_version.sh --check` prüft, dass alles konsistent ist und das Binary die Version enthält.
5. Vor dem Commit den Diff auf **Zugangsdaten** prüfen (das Repo ist öffentlich), dann committen, pushen, Tag `vX.Y.Z` setzen und ein GitHub-Release mit den vier Dateien `bootloader.bin`, `boot_app0.bin`, `partitions.bin`, `firmware.bin` anlegen.

Die Geräte holen `version.json` über `raw.githubusercontent.com` und die Firmware von GitHub Pages (`docs/firmware/firmware.bin`). Es gilt: Ein Gerät bietet nur **höhere** Versionsnummern an.

### Lizenz und Credits

Lizenz **CC BY-NC 4.0** (siehe `LICENSE`); die Wetter-Icons stammen von [Meteocons](https://github.com/basmilius/weather-icons) (MIT, seit Version 1.6.5; früher Dovora), die Schrift ist Montserrat (SIL OFL 1.1), die Bedienelemente-Icons (Home, Zahnrad, Pfeile, Plus, Rechner, Spiel) von [Icons8 Flat Color Icons](https://github.com/icons8/flat-color-icons) (MIT oder Good Boy License); Details in `CREDITS.md`.

---

## English

### Repository layout

| File / folder | Content |
|---|---|
| `WetterCubePlus.ino` | main program (Wi-Fi, data fetching, UI filling, web interface, calculator, game) |
| `webui_html.h` | HTML of the web interface and the setup portal |
| `build_opt.h` | compiler switches (`-Os`, `LV_COLOR_16_SWAP`, `LV_MEM_SIZE`, `LV_MEM_PSRAM`) |
| `lv_conf.h.example` | LVGL configuration (copy as `lv_conf.h` into the Arduino `libraries` folder) |
| `partitions.csv` | custom partition table (2× 4 MB app, rest SPIFFS) |
| `src/ui/` | **PicoPixel** export of the user interface (LVGL 8) |
| `WetterAmpel/` | firmware of the ESP32-C3 add-on |
| `docs/` | GitHub Pages: web installer, `version.json`, `manifest.json`, `firmware/*.bin` |
| `screenshots/` | photos for the README and this wiki |
| `bump_version.sh`, `deploy_ui.sh` | helper scripts (see below) |
| `CHANGELOG.md` / `CHANGELOG.en.md`, `DEVLOG.md` | changes (bilingual) and development diary |

### Building

**Arduino IDE:** board *ESP32S3 Dev Module*, PSRAM *OPI PSRAM*, Flash Size *16 MB*, Partition Scheme *Custom*. Libraries: LovyanGFX (≥ 1.2), LVGL 8.3.x, ArduinoJson. Also provide `lv_conf.h` (see the section "Manual Installation" in the [README](https://github.com/JPPeterson-lab/WetterCubePlus#readme)).

**Command line:**

```bash
arduino-cli compile --fqbn "esp32:esp32:esp32s3:PSRAM=opi,FlashSize=16M,PartitionScheme=custom,UploadSpeed=921600" .
```

Without these options the compiler wrongly reports "sketch too big", because the default partition table applies.

> **Cache trap:** After every change to `build_opt.h`, clear the Arduino sketch cache (`~/Library/Caches/arduino/sketches/…`) and restart the IDE, otherwise the new switches are not applied.
>
> **Duplicate files:** If the Arduino library folder lives in iCloud, conflict copies such as `file 3.c` sometimes appear. They cause "multiple definition" link errors and must be deleted.

### Memory

| Memory | Use |
|---|---|
| **Internal RAM** (about 320 KB usable) | variables, heap (Wi-Fi; HTTPS/TLS needs about 40–50 KB), stacks |
| **PSRAM** (8 MB, slower) | **LVGL memory** (`-DLV_MEM_PSRAM`), draw buffers, radar image, game board, large downloads |
| **Flash** (16 MB) | program, icons, fonts, settings (NVS) |

Since v1.3.0 the LVGL memory lives in PSRAM. That gave the internal heap about 130 KB back (lowest heap level from 25 KB to about 157 KB). With `LV_MEM_PSRAM`, `lv_mem_monitor()` returns no values, so the sketch uses the free PSRAM instead.

**Partitions (16 MB flash):**

| Partition | Size | Purpose |
|---|---|---|
| `nvs` | 20 KB | settings (Wi-Fi, brightness, high scores …), kept across updates |
| `otadata` | 8 KB | remembers the active app slot |
| `app0`, `app1` | 4 MB each | two firmware slots: an update is written to the other one, then the device switches |
| `spiffs` | about 8 MB | reserved, **not used** in the code |

The firmware currently takes about 2.8 MB; about 1.4 MB remain free in the 4 MB slot. **Icons** are therefore created at **128×128** (a 256 icon costs 196 KB, a 128 one 49 KB). The partition table cannot be changed by an update, only via USB or the web installer.

### User interface with PicoPixel

1. Export from PicoPixel to `src/ui/`.
2. Run **`./deploy_ui.sh`**. The script adapts the export (LVGL include, image files `.c` → `.inc`, 0xff color fix, `FADE_IN` → `NONE` to avoid a crash, special character `²`) and checks that all objects used by the sketch still exist.
3. Check after every export: PicoPixel **occasionally renumbers button names**; the wiring (`REG_CB`) in the sketch must match the names.
4. Icons: upload new images at 128×128 and create them at 83×83; PicoPixel computes the zoom from widget and image size itself. Icons set at runtime need their own zoom (`setWetterIcon()` in the sketch).

### Release process

1. `bash bump_version.sh X.Y.Z` sets the version everywhere (firmware, `version.json`, `manifest.json`, web page, README badges).
2. Update `CHANGELOG.md` **and** `CHANGELOG.en.md`, plus `DEVLOG.md`.
3. In the Arduino IDE use **Sketch → Export Compiled Binary**; `firmware.bin` must end up in `docs/firmware/`.
4. `bash bump_version.sh --check` verifies that everything is consistent and the binary contains the version.
5. Before committing, check the diff for **credentials** (the repo is public), then commit, push, create the tag `vX.Y.Z` and a GitHub release with the four files `bootloader.bin`, `boot_app0.bin`, `partitions.bin`, `firmware.bin`.

Devices fetch `version.json` via `raw.githubusercontent.com` and the firmware from GitHub Pages (`docs/firmware/firmware.bin`). A device only offers **higher** version numbers.

### License and credits

License **CC BY-NC 4.0** (see `LICENSE`); the weather icons are from [Meteocons](https://github.com/basmilius/weather-icons) (MIT, since version 1.6.5; formerly Dovora), the font is Montserrat (SIL OFL 1.1), the UI control icons (home, gear, arrows, plus, calculator, game) from [Icons8 Flat Color Icons](https://github.com/icons8/flat-color-icons) (MIT or Good Boy License); details in `CREDITS.md`.
