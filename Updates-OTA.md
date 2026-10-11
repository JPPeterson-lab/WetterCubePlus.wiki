# Updates (OTA)

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Der Cube aktualisiert sich **über WLAN** (OTA, „over the air“), ohne USB-Kabel. Die neue Firmware wird von GitHub Pages geladen.

### Automatische Prüfung und Update-Symbol

- **Zwei Minuten nach dem Start** und danach **alle 6 Stunden** prüft der Cube, ob eine neuere Version veröffentlicht ist (nach einem Fehler nach 1 Stunde erneut).
- Gibt es eine, erscheint oben rechts auf dem **Hauptscreen** ein orangefarbenes **Update-Symbol**. Es bleibt, bis aktualisiert wurde.
- Verglichen werden die Versionsnummern: Eine ältere oder gleiche veröffentlichte Version löst nichts aus.

### Update installieren

- **Am Display:** Symbol antippen, Versionen prüfen, **„Jetzt installieren“** wählen. „Später“ schließt das Fenster.
- **Per Browser:** Web-Oberfläche → *Firmware-Update* → „Auf Updates prüfen“ → „Jetzt installieren“.
- Während der Installation zeigt das Display einen **Fortschrittsbalken**. Das Gerät dabei **nicht vom Strom trennen**; es startet danach selbst neu (ca. 1 Minute).
- Schlägt das Update fehl (z. B. kein Internet), zeigt das Display kurz den Fehler und das Gerät läuft mit der alten Version weiter.

Einstellungen (WLAN, Helligkeit, Bestenliste …) bleiben bei einem Update erhalten.

### Hinweise

- GitHub Pages braucht nach einer Veröffentlichung manchmal einige Minuten, bis die neue Firmware ausgeliefert wird. Bei einem Download-Fehler kurz warten und erneut versuchen.
- Das Gerät bietet nur **neuere** Versionen an. Ein Zurück auf eine ältere Version geht deshalb nicht über den Update-Knopf, sondern nur, indem eine neue, höhere Version mit dem alten Stand veröffentlicht wird.

### Notfall: Firmware per USB neu aufspielen

Startet der Cube gar nicht mehr, kann die Firmware mit dem [Web-Installer](https://jppeterson-lab.github.io/WetterCubePlus/) oder aus der Arduino IDE per USB neu aufgespielt werden. Die Dateien (`bootloader.bin`, `boot_app0.bin`, `partitions.bin`, `firmware.bin`) hängen an jedem [Release](https://github.com/JPPeterson-lab/WetterCubePlus/releases). Den Haken bei „Gerät löschen“ **nicht** setzen, wenn die Einstellungen erhalten bleiben sollen.

---

## English

The cube updates itself **over Wi-Fi** (OTA, "over the air") without a USB cable. The new firmware is downloaded from GitHub Pages.

### Automatic check and update icon

- **Two minutes after start** and then **every 6 hours** the cube checks whether a newer version has been released (after an error it retries after 1 hour).
- If there is one, an orange **update icon** appears in the top right corner of the **main screen**. It stays until the update has been installed.
- Version numbers are compared: an older or identical published version triggers nothing.

### Installing an update

- **On the display:** tap the icon, check the versions, choose **"Jetzt installieren"** (install now). "Später" (later) closes the window.
- **Via browser:** web interface → *Firmware-Update* → "Auf Updates prüfen" → "Jetzt installieren".
- During installation the display shows a **progress bar**. **Do not disconnect the device from power**; it restarts by itself afterwards (about 1 minute).
- If the update fails (e.g. no internet), the display briefly shows the error and the device keeps running the old version.

Settings (Wi-Fi, brightness, high scores …) are kept across an update.

### Notes

- After a release, GitHub Pages sometimes needs a few minutes to serve the new firmware. On a download error, wait a moment and try again.
- The device only offers **newer** versions. Going back to an older version is therefore not possible with the update button; it requires publishing a new, higher version containing the old state.

### Emergency: reinstall the firmware via USB

If the cube no longer starts at all, the firmware can be reinstalled via USB with the [web installer](https://jppeterson-lab.github.io/WetterCubePlus/) or from the Arduino IDE. The files (`bootloader.bin`, `boot_app0.bin`, `partitions.bin`, `firmware.bin`) are attached to every [release](https://github.com/JPPeterson-lab/WetterCubePlus/releases). Do **not** tick "erase device" if you want to keep your settings.
