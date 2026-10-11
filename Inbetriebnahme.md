# Inbetriebnahme / Getting started

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### 1. Firmware aufspielen

**Variante A: Web-Installer (empfohlen, keine Entwicklungsumgebung nötig)**

1. [Web-Installer öffnen](https://jppeterson-lab.github.io/WetterCubePlus/) (nur **Google Chrome** oder **Microsoft Edge**, wegen WebSerial).
2. ESP32-S3 per **USB-C** verbinden und den Anweisungen folgen.
3. **Achtung beim Dialog „Gerät löschen“:** Wird er angehakt, löscht der Installer den gesamten Flash und damit auch alle **Einstellungen und das WLAN-Passwort**. Für ein reines Neuaufspielen ohne Datenverlust **nicht** anhaken.

**Variante B: Arduino IDE** – siehe [Entwicklung](Entwicklung). Danach läuft alles Weitere per Update über WLAN (kein USB mehr nötig).

### 2. Erstkonfiguration

1. Das Gerät startet mit der **Touch-Kalibrierung**: die 4 Kreuzmarkierungen nacheinander antippen.
2. Mit dem Smartphone oder PC das WLAN **„WetterCubePlus-Setup“** verbinden.
3. Der Browser öffnet das Portal automatisch, sonst `http://192.168.4.1` aufrufen.
4. WLAN-Zugangsdaten eingeben.
5. Standort eingeben, **ohne Umlaute** (`Munchen` statt `München`, `Koln` statt `Köln`, `Dusseldorf` statt `Düsseldorf`).
6. DWD-Region / Bundesland wählen (gilt auch für die Radarkarte).
7. Speichern. Das Gerät startet neu.

Danach ist der Cube unter **`http://wettercubeplus.local`** oder der auf dem Display angezeigten IP-Adresse erreichbar.

### Touch neu kalibrieren

Beim Einschalten den Finger auf das Display halten, bis „Neukalibrierung“ erscheint, dann loslassen.

### Wenn die WLAN-Verbindung beim Start nicht klappt

Der Cube versucht es beim Start **zweimal** (je 15 Sekunden). Klappt es nicht, zeigt er den Einrichtungsmodus („WLAN-Verbindung fehlgeschlagen“). Die gespeicherten Zugangsdaten bleiben erhalten, und der Cube **versucht alle 60 Sekunden automatisch erneut**, sich zu verbinden, und startet bei Erfolg selbst neu. Lies im Zweifel das [`/log`](Diagnose-und-Fehlersuche) (im Einrichtungsmodus unter `http://192.168.4.1/log`).

---

## English

### 1. Install the firmware

**Option A: Web installer (recommended, no development environment needed)**

1. [Open the web installer](https://jppeterson-lab.github.io/WetterCubePlus/) (**Google Chrome** or **Microsoft Edge** only, because of WebSerial).
2. Connect the ESP32-S3 via **USB-C** and follow the instructions.
3. **Careful with the "erase device" dialog:** if ticked, the installer erases the whole flash, including all **settings and the Wi-Fi password**. Do **not** tick it when you only want to reinstall without losing data.

**Option B: Arduino IDE** – see [Development](Entwicklung). After that, everything else works through updates over Wi-Fi (no more USB needed).

### 2. First setup

1. The device starts with **touch calibration**: tap the 4 crosshairs one after another.
2. With a smartphone or PC, connect to the Wi-Fi **"WetterCubePlus-Setup"**.
3. The browser opens the portal automatically; otherwise open `http://192.168.4.1`.
4. Enter your Wi-Fi credentials.
5. Enter your location **without umlauts** (`Munchen` instead of `München`, `Koln` instead of `Köln`, `Dusseldorf` instead of `Düsseldorf`).
6. Choose your DWD region / federal state (also used for the radar map).
7. Save. The device restarts.

Afterwards the cube is reachable at **`http://wettercubeplus.local`** or the IP address shown on the display.

### Re-calibrate touch

Hold a finger on the display while powering on until "Neukalibrierung" appears, then let go.

### If the Wi-Fi connection fails at startup

At startup the cube tries **twice** (15 seconds each). If that fails it shows the setup mode ("WLAN-Verbindung fehlgeschlagen"). The saved credentials are kept, and the cube **automatically retries every 60 seconds** and restarts on success. When in doubt, read [`/log`](Diagnose-und-Fehlersuche) (in setup mode at `http://192.168.4.1/log`).
