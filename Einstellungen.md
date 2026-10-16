# Einstellungen / Settings

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Einstellungen lassen sich an zwei Stellen ändern: in der **Web-Oberfläche** (`http://wettercubeplus.local`) und direkt am **Menü-Screen** des Displays (Zahnrad-Symbol auf dem Hauptscreen).

### Web-Oberfläche

| Bereich | Einstellung |
|---|---|
| **Display** | Helligkeit 10–100 % (Slider, sofort aktiv) |
| | Dimm-Timeout: Aus / 1 / 3 / 5 / 10 Minuten |
| | Nachtmodus: Von/Bis (15-Minuten-Schritte) mit eigener Nacht-Helligkeit 0–50 % |
| **Warnungen** | Pollenwarnung ein/aus, Schwellwert: Gering / Mittel / Hoch / Sehr hoch |
| **Hauptscreen** | „Rechtes Feld“: zeigt Pollen (deine Allergene) oder Biowetter (deine vier Kategorien); die zwei stärksten Werte werden gezeigt. „Regenbalken im Temperaturverlauf“ ein/aus |
| **Hinweise** | Regen-, Frost- und UV-Hinweis der Kachel auf dem Hauptscreen je ein/aus (Standard: alle an) |
| **Meine Allergene** | Schalter für Hasel, Erle, Esche, Birke, Gräser, Roggen, Beifuß, Ambrosia: Pollenwarnung, Gesundheitsscreen und die zwei Pollen auf dem Hauptscreen berücksichtigen nur die gewählten (nicht gewählte zeigen auf dem Gesundheitsscreen „-“) |
| **DWD-Region** | Bundesland für Wetterwarnungen und Radarkarte |
| **Biowetter** | DWD-Zone (A–K) |
| | Wetterfühligkeit: 4 Kategorien für den Gesundheitsscreen frei wählbar (Herz/Kreislauf, Atemwege, Rheuma, Migräne, Psyche, Erkältungsrisiko, UV/Licht) |
| **Ampel-Konfiguration** | Modus (Temperatur / Pollen / Luftqualität) und Temperaturbereiche für Grün/Gelb/Rot der [WetterAmpel](WetterAmpel), mit Live-Anzeige, was die Ampel gerade auslöst |
| **Einstellungen sichern** | „Einstellungen herunterladen“ speichert alle Einstellungen als Datei (ohne WLAN-Passwort); „Wiederherstellen“ spielt eine solche Datei ein und startet das Gerät neu |
| **WLAN** | „WLAN ändern“ für neue Zugangsdaten |
| **Firmware** | Auf Updates prüfen, Version anzeigen und installieren (siehe [Updates](Updates-OTA)); „Log ansehen“ öffnet das [Diagnose-Log](Diagnose-und-Fehlersuche) |

### Menü-Screen am Display

| Element | Funktion |
|---|---|
| Helligkeitsregler | stellt die Helligkeit direkt ein und speichert sie |
| Schalter Pollenwarnung / DWD-Warnungen | schaltet die jeweilige Warnung an oder aus |
| Schalter „Bio statt Pollen“ | rechtes Feld des Hauptscreens: Biowetter statt Pollen anzeigen |
| Hell/Dunkel-Umschalter | wechselt zwischen hellem und dunklem Farbthema |
| Spiel-Symbol | startet **Bubblebreaker** |
| Rechner-Symbol | öffnet den **Taschenrechner** |
| Versionsanzeige | zeigt die installierte Firmware-Version |

### Standardwerte (nach Neuinstallation mit Löschen des Flashs)

| Einstellung | Standard |
|---|---|
| Helligkeit | 80 % |
| Dimm-Timeout | 3 Minuten |
| Nachtmodus | aus (22:00 bis 06:00, Nacht-Helligkeit 10 %) |
| Pollenwarnung | an |
| Allergene | alle acht gewählt |
| Ampel | Grün 15–19 °C, Gelb 20–24 °C, Rot 25–99 °C |
| Biowetter-Zone | A |

Alle Einstellungen bleiben bei Firmware-Updates erhalten. Sie gehen nur verloren, wenn der gesamte Flash gelöscht wird (z. B. „Gerät löschen“ im Web-Installer oder „Erase All Flash“ in der Arduino IDE). Tipp: Vorher in der Web-Oberfläche **Einstellungen herunterladen**, dann lassen sie sich danach mit **Wiederherstellen** wieder einspielen (nur das WLAN muss neu eingerichtet werden).

---

## English

Settings can be changed in two places: the **web interface** (`http://wettercubeplus.local`) and directly on the **menu screen** of the display (gear icon on the main screen).

### Web interface

| Area | Setting |
|---|---|
| **Display** | Brightness 10–100 % (slider, applied immediately) |
| | Dim timeout: off / 1 / 3 / 5 / 10 minutes |
| | Night mode: from/to (15-minute steps) with its own night brightness 0–50 % |
| **Warnings** | Pollen warning on/off, threshold: low / medium / high / very high |
| **Main screen** | "Rechtes Feld" (right-hand field): shows pollen (your allergens) or biowetter (your four categories); the two strongest values are shown. "Regenbalken im Temperaturverlauf" (rain bars in the temperature chart) on/off |
| **Hints** | Rain, frost and UV hint of the tile on the main screen, each on/off (default: all on) |
| **My allergens** | Switches for hazel, alder, ash, birch, grass, rye, mugwort, ragweed: the pollen warning, the health screen and the two pollen on the main screen consider only the selected ones (unselected show "-" on the health screen) |
| **DWD region** | Federal state for weather warnings and radar map |
| **Biowetter (health weather)** | DWD zone (A–K) |
| | Weather sensitivity: 4 categories for the health screen (heart/circulation, airways, rheumatism, migraine, mental, cold risk, UV/light) |
| **Traffic-light configuration** | Mode (temperature / pollen / air quality) and temperature ranges for green/yellow/red of the [WetterAmpel](WetterAmpel), with live display of what the light currently shows |
| **Settings backup** | "Einstellungen herunterladen" saves all settings as a file (without the Wi-Fi password); "Wiederherstellen" restores such a file and restarts the device |
| **Wi-Fi** | "WLAN ändern" to enter new credentials |
| **Firmware** | Check for updates, show version and install (see [Updates](Updates-OTA)); "Log ansehen" opens the [diagnostic log](Diagnose-und-Fehlersuche) |

### Menu screen on the display

| Element | Function |
|---|---|
| Brightness slider | sets and saves the brightness directly |
| Pollen warning / DWD warnings switches | turn the respective warning on or off |
| "Bio statt Pollen" switch | right-hand field of the main screen: show biowetter instead of pollen |
| Light/dark switch | toggles between the light and dark color theme |
| Game icon | starts **Bubblebreaker** |
| Calculator icon | opens the **calculator** |
| Version label | shows the installed firmware version |

### Defaults (after a fresh install that erased the flash)

| Setting | Default |
|---|---|
| Brightness | 80 % |
| Dim timeout | 3 minutes |
| Night mode | off (22:00 to 06:00, night brightness 10 %) |
| Pollen warning | on |
| Allergens | all eight selected |
| Traffic light | green 15–19 °C, yellow 20–24 °C, red 25–99 °C |
| Biowetter zone | A |

All settings are kept across firmware updates. They are only lost when the entire flash is erased (e.g. "erase device" in the web installer or "Erase All Flash" in the Arduino IDE). Tip: first use **Einstellungen herunterladen** in the web interface; afterwards **Wiederherstellen** brings them back (only the Wi-Fi has to be set up again).
