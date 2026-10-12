# WetterAmpel (ESP32-C3)

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Die WetterAmpel ist ein eigenständiges WLAN-Zusatzgerät. Es fragt den WetterCubePlus ab und zeigt die Temperatur über **drei WS2812B-LEDs** als Ampel an. Die Firmware liegt unter [`WetterAmpel/WetterAmpel.ino`](https://github.com/JPPeterson-lab/WetterCubePlus/blob/main/WetterAmpel/WetterAmpel.ino).

### Anzeige

| LED | Bedeutung |
|---|---|
| Grün | Temperatur im grünen Bereich (Standard 15–19 °C) |
| Gelb | Temperatur im gelben Bereich (Standard 20–24 °C) |
| Rot | Temperatur im roten Bereich (Standard 25–99 °C) |
| alle blinken rot | DWD-Warnung aktiv, am Cube noch nicht bestätigt |
| kurzes weißes Blitzen | Abfrage des Cubes fehlgeschlagen (die letzte Farbe bleibt stehen) |

Die Bereiche stellst du in der Web-Oberfläche des Cubes unter **Ampel-Konfiguration** ein.

#### Modi

Unter **Ampel-Konfiguration → Was die Ampel anzeigt** wählst du, was die LEDs bedeuten. Die Ampel selbst muss dafür nicht neu geflasht werden.

| Modus | Grün | Gelb | Rot |
|---|---|---|---|
| **Temperatur** (Standard) | im grünen Bereich | im gelben Bereich | im roten Bereich |
| **Pollen (meine Allergene)** | keine bis geringe Belastung | mittlere bis hohe Belastung | starke Belastung |
| **Luftqualität** | europäischer AQI bis 40 (gut, mittel) | AQI bis 60 (mäßig) | AQI über 60 (schlecht oder schlechter) |

Beim Modus Pollen zählt der schlimmste der unter **Meine Allergene** gewählten Pollen. Die DWD-Warnung lässt die Ampel in jedem Modus blinken. Fehlen die Daten, bleibt die Ampel aus. Die WebUI zeigt neben der Farbe, was sie ausgelöst hat (z. B. „Birke (Stufe 2.5 von 3)“).

### Bauteile und Verdrahtung

| Komponente | Typ |
|---|---|
| Mikrocontroller | ESP32-C3 (z. B. Super Mini), WLAN integriert |
| LEDs | 3× WS2812B, in Reihe |
| Stromversorgung | 5 V über USB |

| Funktion | Anschluss |
|---|---|
| WS2812B Daten (erste LED, DIN) | **GPIO 8** |
| WS2812B VCC | 5 V |
| WS2812B GND | GND |

Die LEDs sind als Kette verdrahtet (DIN → DOUT → DIN → …): LED 0 grün (unten), LED 1 gelb (mittig), LED 2 rot (oben). Empfohlen sind ein Widerstand von 300–470 Ω in der Datenleitung und ein 100-µF-Kondensator zwischen VCC und GND.

### Firmware flashen

1. In `WetterAmpel.ino` oben im Konfigurationsblock **WLAN-Name, Passwort und die IP des Cubes** eintragen (`WIFI_SSID`, `WIFI_PASSWORD`, `CUBE_HOST`).
2. Mit der Arduino IDE auf den ESP32-C3 aufspielen (Bibliotheken: FastLED und ArduinoJson).

> **Wichtig:** Die Zugangsdaten nur **lokal** eintragen und **nie committen**. Das Repository ist öffentlich; im Repo stehen bewusst nur Platzhalter (`xxx`).

### Verhalten der Firmware

- Fragt alle **30 Sekunden** `GET http://<CUBE_HOST>/api/ampel` ab.
- Ist das WLAN länger als **2 Minuten** weg, startet die Ampel selbst neu (ein einfaches „Wiederverbinden“ blieb früher auf manchen Modulen hängen).
- Zusätzlich startet sie vorsorglich **alle 24 Stunden** neu.

### API des Cubes

`GET /api/ampel` liefert zum Beispiel:

```json
{
  "temperature": 22.4,
  "data_age_min": 3,
  "dwd_warning": false,
  "active": "yellow",
  "mode": "temperature",
  "detail": "22.4 °C",
  "thresholds": {
    "green":  { "min": 15, "max": 19 },
    "yellow": { "min": 20, "max": 24 },
    "red":    { "min": 25, "max": 99 }
  }
}
```

`mode` ist `temperature`, `pollen` oder `air`, `detail` beschreibt die aktuelle Anzeige. `data_age_min` zeigt, wie alt der letzte erfolgreiche Wetterabruf ist. `dwd_warning: true` heißt: aktive DWD-Warnung, am Cube noch nicht durch Öffnen der Warnkarte bestätigt.

---

## English

The WetterAmpel is a standalone Wi-Fi add-on. It queries the WetterCubePlus and shows the temperature as a traffic light using **three WS2812B LEDs**. The firmware is at [`WetterAmpel/WetterAmpel.ino`](https://github.com/JPPeterson-lab/WetterCubePlus/blob/main/WetterAmpel/WetterAmpel.ino).

### Display

| LED | Meaning |
|---|---|
| Green | temperature in the green range (default 15–19 °C) |
| Yellow | temperature in the yellow range (default 20–24 °C) |
| Red | temperature in the red range (default 25–99 °C) |
| all blink red | DWD warning active, not yet acknowledged on the cube |
| short white flash | request to the cube failed (the last color stays on) |

You set the ranges in the cube's web interface under **Ampel-Konfiguration**.

#### Modes

Under **Ampel-Konfiguration → Was die Ampel anzeigt** you choose what the LEDs mean. The traffic light itself does not need to be reflashed.

| Mode | Green | Yellow | Red |
|---|---|---|---|
| **Temperature** (default) | in the green range | in the yellow range | in the red range |
| **Pollen (my allergens)** | none to low load | medium to high load | strong load |
| **Air quality** | European AQI up to 40 (good, medium) | AQI up to 60 (moderate) | AQI above 60 (poor or worse) |

In pollen mode the worst of the pollen selected under **Meine Allergene** counts. A DWD warning makes the light blink in every mode. If data is missing, the light stays off. The WebUI shows next to the color what triggered it (e.g. "Birke (Stufe 2.5 von 3)").

### Parts and wiring

| Component | Type |
|---|---|
| Microcontroller | ESP32-C3 (e.g. Super Mini), Wi-Fi built in |
| LEDs | 3× WS2812B, in series |
| Power | 5 V via USB |

| Function | Connection |
|---|---|
| WS2812B data (first LED, DIN) | **GPIO 8** |
| WS2812B VCC | 5 V |
| WS2812B GND | GND |

The LEDs are wired as a chain (DIN → DOUT → DIN → …): LED 0 green (bottom), LED 1 yellow (middle), LED 2 red (top). A 300–470 Ω resistor in the data line and a 100 µF capacitor between VCC and GND are recommended.

### Flashing the firmware

1. In the configuration block at the top of `WetterAmpel.ino`, enter **your Wi-Fi name, password and the cube's IP** (`WIFI_SSID`, `WIFI_PASSWORD`, `CUBE_HOST`).
2. Upload to the ESP32-C3 with the Arduino IDE (libraries: FastLED and ArduinoJson).

> **Important:** Enter the credentials **locally only** and **never commit** them. The repository is public; the repo intentionally contains only placeholders (`xxx`).

### Firmware behavior

- Polls `GET http://<CUBE_HOST>/api/ampel` every **30 seconds**.
- If Wi-Fi is gone for more than **2 minutes**, the traffic light restarts itself (a plain "reconnect" used to hang on some modules).
- It also restarts preventively **every 24 hours**.

### Cube API

`GET /api/ampel` returns, for example:

```json
{
  "temperature": 22.4,
  "data_age_min": 3,
  "dwd_warning": false,
  "active": "yellow",
  "mode": "temperature",
  "detail": "22.4 °C",
  "thresholds": {
    "green":  { "min": 15, "max": 19 },
    "yellow": { "min": 20, "max": 24 },
    "red":    { "min": 25, "max": 99 }
  }
}
```

`mode` is `temperature`, `pollen` or `air`, `detail` describes the current display. `data_age_min` shows how old the last successful weather fetch is. `dwd_warning: true` means an active DWD warning that has not yet been acknowledged on the cube by opening the warning map.
