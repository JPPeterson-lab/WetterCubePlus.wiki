# Hardware und Verkabelung / Hardware and wiring

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

**Hinweis zum Aufbau:** Der WetterCubePlus richtet sich an Leute mit etwas Elektronik-Kenntnis: Beim Aufbau müssen Kabel gecrimpt und Bauteile gelötet werden. Wer das nicht möchte, ist mit dem [WetterCube Fusion](https://github.com/JPPeterson-lab/WetterCube-Fusion) besser bedient. Bei den neueren Geräten (Fusion und Next) setze ich deshalb auf komplette Boards mit integriertem Display: Der Bau ist so auch für Leute einfach, die sich mit dem Verkabeln von ESP32 und Co. nicht auskennen.

### Bauteile

| Komponente | Typ |
|---|---|
| Mikrocontroller | ESP32-S3 **N16R8** (16 MB Flash, 8 MB OPI-PSRAM) |
| Display | ILI9488, 3,5", 480×320 Pixel, SPI (Modul „3.5'' TFT SPI 480x320“) |
| Touch | XPT2046, resistiv, **eigener SPI-Bus** |
| Hintergrundbeleuchtung | PWM über den ESP-IDF-LEDC-Treiber, GPIO 17 |

### Display (ILI9488), SPI2

| Display-Pin | ESP32-S3 | Hinweis |
|---|---|---|
| VCC | 3,3 V | **nicht 5 V** |
| GND | GND | |
| CS | GPIO 15 | Chip Select |
| RST | GPIO 16 | Reset |
| DC / RS | GPIO 2 | Daten/Befehl |
| MOSI / SDI | GPIO 13 | SPI-Daten |
| SCK / CLK | GPIO 14 | SPI-Takt |
| LED / BL | GPIO 17 | Hintergrundlicht (PWM) |
| MISO / SDO | GPIO 12 | optional (nur für Lesebefehle) |

### Touch (XPT2046), eigener Bus SPI3

Das Modul hat **eigene Touch-Pins**: `T_CLK`, `T_DIN` und `T_DO` sind **nicht** mit `SCK`, `SDI` und `SDO` des Displays verbunden.

| Touch-Pin | ESP32-S3 | Hinweis |
|---|---|---|
| T_CLK | GPIO 6 | eigener Bus |
| T_DIN | GPIO 7 | Touch-MOSI |
| T_DO | GPIO 8 | Touch-MISO |
| T_CS | GPIO 21 | Chip Select |
| T_IRQ | GPIO 18 | nicht genutzt (der Touch wird abgefragt) |

### Spannungsversorgung

| ESP32-S3 | Anschluss |
|---|---|
| 5V / VIN | USB oder extern 5 V |
| 3,3 V | Display-VCC und Touch-VCC |
| GND | gemeinsame Masse |

Der ESP32-S3 braucht beim WLAN-Senden kurze Stromspitzen, dazu kommen Display und Hintergrundlicht. Empfohlen sind ein **Netzteil mit mindestens 5 V / 2 A** und ein **kurzes, dickes USB-Kabel**. Ein schwaches Netzteil oder Kabel kann beim Kaltstart zu WLAN-Fehlern oder einem Brownout-Reset führen (siehe [Diagnose und Fehlersuche](Diagnose-und-Fehlersuche)).

### Hinweise

- **GPIO 33–37 nicht verwenden!** Sie sind beim N16R8 intern für das OPI-PSRAM reserviert.
- **GPIO 19/20** sind USB D−/D+, für normale Ein-/Ausgänge vermeiden.
- **GPIO 0** ist ein Strapping-Pin (Boot), als Eingang nur mit Pull-Up verwenden.
- Das Display-Modul hat meist einen eigenen 3,3-V-Pegelwandler. Auch wenn das Modul mit 5 V arbeiten kann: an VCC nur 3,3 V anlegen, sofern kein getrennter 3,3-V-Eingang vorhanden ist.
- Die Hintergrundbeleuchtung kann direkt an GPIO 17 hängen. Für hellere LEDs einen NPN-Transistor (z. B. BC547) als Schalter verwenden.
- Als Display-Treiber wird **LovyanGFX** verwendet (nicht TFT_eSPI): Es kommt mit dem PSRAM des ESP32-S3 und dem separaten Touch-SPI-Bus zurecht.

Die Verkabelung steht auch im Repository: [`WIRING.md`](https://github.com/JPPeterson-lab/WetterCubePlus/blob/main/WIRING.md).

---

## English

**Note on assembly:** The WetterCubePlus is aimed at people with some knowledge of electronics: during assembly, cables have to be crimped and parts soldered. If you do not want that, the [WetterCube Fusion](https://github.com/JPPeterson-lab/WetterCube-Fusion) is the better choice. That is why, for the newer devices (Fusion and Next), I rely on complete boards with an integrated display: building is easy even for people who know nothing about wiring up an ESP32 and the like.

### Parts

| Component | Type |
|---|---|
| Microcontroller | ESP32-S3 **N16R8** (16 MB flash, 8 MB OPI PSRAM) |
| Display | ILI9488, 3.5", 480×320 pixels, SPI ("3.5'' TFT SPI 480x320" module) |
| Touch | XPT2046, resistive, **separate SPI bus** |
| Backlight | PWM via the ESP-IDF LEDC driver, GPIO 17 |

### Display (ILI9488), SPI2

| Display pin | ESP32-S3 | Note |
|---|---|---|
| VCC | 3.3 V | **not 5 V** |
| GND | GND | |
| CS | GPIO 15 | chip select |
| RST | GPIO 16 | reset |
| DC / RS | GPIO 2 | data/command |
| MOSI / SDI | GPIO 13 | SPI data |
| SCK / CLK | GPIO 14 | SPI clock |
| LED / BL | GPIO 17 | backlight (PWM) |
| MISO / SDO | GPIO 12 | optional (read commands only) |

### Touch (XPT2046), separate bus SPI3

The module has **its own touch pins**: `T_CLK`, `T_DIN` and `T_DO` are **not** connected to the display's `SCK`, `SDI` and `SDO`.

| Touch pin | ESP32-S3 | Note |
|---|---|---|
| T_CLK | GPIO 6 | separate bus |
| T_DIN | GPIO 7 | touch MOSI |
| T_DO | GPIO 8 | touch MISO |
| T_CS | GPIO 21 | chip select |
| T_IRQ | GPIO 18 | not used (touch is polled) |

### Power supply

| ESP32-S3 | Connection |
|---|---|
| 5V / VIN | USB or external 5 V |
| 3.3 V | display VCC and touch VCC |
| GND | common ground |

The ESP32-S3 draws short current peaks when transmitting over Wi-Fi, on top of the display and backlight. A **power supply of at least 5 V / 2 A** and a **short, thick USB cable** are recommended. A weak supply or cable can cause Wi-Fi failures or a brownout reset at cold start (see [Diagnostics and troubleshooting](Diagnose-und-Fehlersuche)).

### Notes

- **Do not use GPIO 33–37!** On the N16R8 they are reserved internally for the OPI PSRAM.
- **GPIO 19/20** are USB D−/D+; avoid them for normal I/O.
- **GPIO 0** is a strapping pin (boot); use it as an input only with a pull-up.
- The display module usually has its own 3.3 V level shifter. Even if the module can run on 5 V: apply only 3.3 V to VCC unless a separate 3.3 V input exists.
- The backlight can be connected directly to GPIO 17. For brighter LEDs use an NPN transistor (e.g. BC547) as a switch.
- **LovyanGFX** is used as the display driver (not TFT_eSPI): it copes with the ESP32-S3 PSRAM and the separate touch SPI bus.

The wiring is also in the repository: [`WIRING.md`](https://github.com/JPPeterson-lab/WetterCubePlus/blob/main/WIRING.md).
