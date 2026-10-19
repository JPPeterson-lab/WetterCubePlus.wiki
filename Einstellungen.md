# Einstellungen / Settings

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Einstellungen lassen sich an zwei Stellen ändern: in der **Web-Oberfläche** (`http://wettercubeplus.local`) und direkt am **Menü-Screen** des Displays (Zahnrad-Symbol auf dem Hauptscreen).

### Web-Oberfläche

Die Web-Oberfläche hat vier **Reiter**. Der gewählte Reiter bleibt beim Neuladen erhalten und lässt sich per Link öffnen (z. B. `http://wettercubeplus.local/#system`). Oben rechts wechselst du zwischen **hellem und dunklem Design** (ohne Wahl gilt die Einstellung deines Browsers). Auf den Reitern *Anzeige* und *Wetter & Daten* bleibt **„Einstellungen speichern“** unten sichtbar, ein Hinweis zeigt ungespeicherte Änderungen.

| Reiter | Karte | Einstellung |
|---|---|---|
| **Anzeige** | Display | Helligkeit 10–100 % (Slider), Dimm-Timeout: Aus / 1 / 3 / 5 / 10 Minuten |
| | Nachtmodus | Schalter, Von/Bis (15-Minuten-Schritte), eigene Nacht-Helligkeit 0–50 % |
| | Hauptscreen | „Rechtes Feld“: zeigt Pollen (deine Allergene) oder Biowetter (deine vier Kategorien), die zwei stärksten Werte. „Regenbalken im Temperaturverlauf“ ein/aus |
| | Hinweis-Kachel | Regen-, Sturm-, Frost- und UV-Hinweis je ein/aus (Standard: alle an) |
| **Wetter & Daten** | Standort & Region | Stadt (ohne Umlaute) und DWD-Pollenregion (Bundesland für Warnungen und Radarkarte) |
| | Warnungen | Pollenwarnung ein/aus, DWD-Wetterwarnungen ein/aus, Pollen-Warnschwelle: Gering / Mittel / Hoch / Stark |
| | Meine Allergene | Schalter für Hasel, Erle, Esche, Birke, Gräser, Roggen, Beifuß, Ambrosia: Pollenwarnung, Gesundheitsscreen und die zwei Pollen auf dem Hauptscreen berücksichtigen nur die gewählten |
| | Biowetter | DWD-Zone (A–K); Wetterfühligkeit: 4 Kategorien für den Gesundheitsscreen frei wählbar |
| **Ampel** | Ampel-Konfiguration |Modus (Temperatur / Pollen / Luftqualität) und Temperaturbereiche für Grün/Gelb/Rot der [WetterAmpel](WetterAmpel), mit Live-Anzeige, was die Ampel gerade auslöst ||
| **System** | Firmware-Update |Auf Updates prüfen, Version anzeigen und installieren (siehe [Updates](Updates-OTA)); „Log ansehen“ öffnet das [Diagnose-Log](Diagnose-und-Fehlersuche) ||
| | Einstellungen sichern |„Einstellungen herunterladen“ speichert alle Einstellungen als Datei (ohne WLAN-Passwort); „Wiederherstellen“ spielt eine solche Datei ein und startet das Gerät neu ||
| | WLAN | „WLAN ändern“ für neue Zugangsdaten |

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

The web interface has four **tabs**. The chosen tab stays when you reload and can be opened by link (e.g. `http://wettercubeplus.local/#system`). At the top right you switch between the **light and dark design** (without a choice your browser setting applies). On the *Anzeige* and *Wetter & Daten* tabs **"Einstellungen speichern"** (save settings) stays visible at the bottom, and a note shows unsaved changes.

| Tab | Card | Setting |
|---|---|---|
| **Anzeige** (display) | Display | Brightness 10–100 % (slider), dim timeout: off / 1 / 3 / 5 / 10 minutes |
| | Night mode | Switch, from/to (15-minute steps), own night brightness 0–50 % |
| | Main screen | "Rechtes Feld" (right-hand field): shows pollen (your allergens) or biowetter (your four categories), the two strongest values. "Regenbalken im Temperaturverlauf" (rain bars in the temperature chart) on/off |
| | Hint tile | Rain, storm, frost and UV hint each on/off (default: all on) |
| **Wetter & Daten** (weather & data) | Location & region | City (without umlauts) and DWD pollen region (federal state for warnings and radar map) |
| | Warnings | Pollen warning on/off, DWD weather warnings on/off, pollen warning threshold: low / medium / high / strong |
| | My allergens | Switches for hazel, alder, ash, birch, grass, rye, mugwort, ragweed: the pollen warning, the health screen and the two pollen on the main screen consider only the selected ones |
| | Biowetter | DWD zone (A–K); weather sensitivity: 4 categories for the health screen |
| **Ampel** (traffic light) | Traffic-light configuration |Mode (temperature / pollen / air quality) and temperature ranges for green/yellow/red of the [WetterAmpel](WetterAmpel), with live display of what the light currently shows ||
| **System** | Firmware update |Check for updates, show version and install (see [Updates](Updates-OTA)); "Log ansehen" opens the [diagnostic log](Diagnose-und-Fehlersuche) ||
| | Settings backup |"Einstellungen herunterladen" saves all settings as a file (without the Wi-Fi password); "Wiederherstellen" restores such a file and restarts the device ||
| | Wi-Fi | "WLAN ändern" to enter new credentials |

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
