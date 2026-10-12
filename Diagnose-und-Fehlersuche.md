# Diagnose und Fehlersuche / Diagnostics and troubleshooting

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Das `/log` lesen

Der Cube führt ein kleines Protokoll im Speicher (die letzten 40 Einträge, nach einem Neustart leer). Es lässt sich im Browser öffnen:

- im Normalbetrieb: **`http://wettercubeplus.local/log`** (oder in der Web-Oberfläche in der Karte „Firmware-Update“ auf **Log ansehen** klicken)
- im Einrichtungsmodus (Handy am Netz „WetterCubePlus-Setup“): **`http://192.168.4.1/log`**

| Zeile im Kopf | Bedeutung |
|---|---|
| Aktueller freier Heap | freier interner RAM, in Klammern der **tiefste Stand seit dem Start** |
| PSRAM | freier externer RAM (von 8 MB), tiefster Stand, größter freier Block |
| Uptime | Minuten seit dem Start |
| LVGL-Speicher | „Pool im PSRAM“ mit dem freien PSRAM |
| Letzter Neustart | Strom angeschlossen, Software-Neustart (z. B. nach Update), Absturz, Watchdog oder **Brownout** |
| WLAN beim Start | Dauer und Signalstärke oder der Fehlergrund |
| WLAN jetzt | Netzwerk, Signalstärke und IP-Adresse |
| Standort | Stadt mit Koordinaten (0,0000 heißt: noch nicht gefunden) |
| Letzter erfolgreicher Abruf | wie lange der letzte erfolgreiche Abruf je Datenquelle her ist (Wetter, DWD-Pollen, Pollen/Luft, DWD-Warnungen, Radar, Biowetter) |
| Update | installierte und neueste bekannte Version, letzte Prüfung |
| Letzte /api/ampel-Anfrage | wie lange her die [WetterAmpel](WetterAmpel) sich gemeldet hat (normal höchstens 30 s) |

Darunter stehen die Ereignisse, neueste zuerst. Erfolgreiche Abrufe stehen **nicht** einzeln im Log (sonst wäre es schnell voll), sondern als Zeitangabe im Kopf; Fehlschläge stehen mit Grund darin:

| Eintrag | Bedeutung |
|---|---|
| `[Boot] v1.6.2, Neustart-Grund: …` | Start mit Grund des Neustarts |
| `[WLAN] verbunden nach 1.6 s, Signal -61 dBm` | WLAN steht |
| `[WLAN] Versuch … fehlgeschlagen: …` / `Verbindung beim Start fehlgeschlagen, Einrichtungsmodus …` | WLAN nicht erreicht, mit Grund; danach öffnet sich das Portal |
| `[Start] mDNS: wettercubeplus.local`, `[Start] Web-UI laeuft: http://…/` | Name und Web-Oberfläche sind erreichbar (bei „mDNS konnte nicht gestartet werden“ nur per IP-Adresse) |
| `[Portal] Einrichtungsmodus offen …` | Einrichtungsportal ist an |
| `[Geo] Suche 'Berlin'` / `Gefunden: 52.5200, 13.4050` | Stadt wurde gefunden |
| `[Geo] Fehlgeschlagen für '…': kein Treffer` / `HTTP …` / `JSON-Fehler` | Stadtname nicht gefunden (Umlaute? Tippfehler?) oder keine Verbindung |
| `[Wetter] HTTP-Fetch fehlgeschlagen: Code 503 (freeHeap=…) …` | Wetterabruf fehlgeschlagen; der Anfang der Server-Antwort steht dahinter. Ein zweiter Versuch folgt nach 3 s, danach nach 60 s |
| `[Wetter] JSON-Parse fehlgeschlagen: …` | die Antwort ließ sich nicht lesen |
| `[Pollen] DWD-Abruf fehlgeschlagen: HTTP …` / `DWD JSON-Fehler` / `DWD-Region … nicht gefunden` | DWD-Pollenflug (3-Tage-Werte) |
| `[Pollen] Open-Meteo-Abruf fehlgeschlagen: HTTP …` / `JSON-Fehler` | Pollen- und Luftqualitätsdaten (Open-Meteo) |
| `[Warnungen] DWD-Abruf fehlgeschlagen: HTTP …` / `JSON-Fehler` | DWD-Wetterwarnungen |
| `[Biowetter] DWD-Abruf fehlgeschlagen …` / `Zone … nicht gefunden` | Biowetter |
| `[Radar] Abruf fehlgeschlagen …` / `PNG-Fehler …` / `zu wenig PSRAM …` | Radarbild konnte nicht geladen oder dekodiert werden |
| `[Config] gespeichert` / `Standort geaendert: …` | Änderungen über die Web-Oberfläche |
| `[Sicherung] … Einstellungen wiederhergestellt, Neustart` | Einstellungen aus einer Sicherung eingespielt |
| `[Update] Pruefung: installiert …, verfuegbar …` / `Pruefung fehlgeschlagen …` | Versionsprüfung, siehe [Updates](Updates-OTA) |
| `[Update] Neue Version verfuegbar: …` | ein neueres Update steht bereit |
| `[OTA] Lade …`, `… Bytes geschrieben, Neustart` / `Fehler: …` | Update läuft, ist fertig oder fehlgeschlagen |
| `[Rechner] geoeffnet, Speicher frei: …` | Taschenrechner geöffnet (Speicherbedarf) |

**Richtwerte (Betrieb):** Heap tiefster Stand deutlich über 100 KB, PSRAM-Spitze etwa 1,4 MB von 8 MB.

### Typische Probleme

| Problem | Ursache und Abhilfe |
|---|---|
| Cube zeigt den **Einrichtungsmodus**, obwohl das WLAN eingerichtet war | „WLAN-Verbindung fehlgeschlagen“: Die Zugangsdaten sind noch gespeichert. Router erreichbar? 2,4-GHz-WLAN aktiv? Der Cube versucht alle 60 Sekunden von selbst neu. Im `/log` steht der Grund unter „WLAN beim Start“ |
| „Bitte den WetterCube konfigurieren“ | Die Einstellungen sind leer (z. B. nach „Gerät löschen“ im Web-Installer). Erstkonfiguration wiederholen |
| Aussetzer nach dem Einstecken | Verdacht Netzteil/Kabel: im `/log` „Letzter Neustart: BROWNOUT“? Dann ein Netzteil mit mindestens 5 V / 2 A und ein kurzes Kabel verwenden |
| WLAN-Fehlergrund „Netzwerk nicht gefunden“ | Name falsch geschrieben, Router zu weit weg oder nur 5 GHz aktiv |
| WLAN-Fehlergrund „Passwort?“ | Passwort falsch: über das Portal neu eingeben |
| Update-Symbol erscheint nicht | Es erscheint nur, wenn eine **neuere** Version veröffentlicht ist, und nur auf dem Hauptscreen. In der Web-Oberfläche „Auf Updates prüfen“ zwingt eine sofortige Prüfung |
| Update bricht mit „download error“ ab | GitHub Pages liefert die neue Firmware manchmal erst nach einigen Minuten. Kurz warten und wiederholen |
| Wetterwerte stehen still | `/log` ansehen: Abruffehler stehen dort mit Heap-Stand. Die Tiefststände zeigen, ob Speicher knapp war |
| Ampel zeigt dauerhaft dieselbe Farbe | „Letzte /api/ampel-Anfrage“ im `/log` prüfen: Deutlich über 30 s heißt, die Ampel meldet sich nicht (WLAN oder Gerät prüfen) |
| Touch trifft falsch | Beim Einschalten den Finger auf das Display halten und neu kalibrieren |

---

## English

### Reading `/log`

The cube keeps a small log in memory (the last 40 entries, empty after a restart). Open it in the browser:

- during normal operation: **`http://wettercubeplus.local/log`** (or click **Log ansehen** in the "Firmware-Update" card of the web interface)
- in setup mode (phone on the "WetterCubePlus-Setup" network): **`http://192.168.4.1/log`**

| Header line | Meaning |
|---|---|
| Aktueller freier Heap | free internal RAM, with the **lowest level since start** in brackets |
| PSRAM | free external RAM (of 8 MB), lowest level, largest free block |
| Uptime | minutes since start |
| LVGL-Speicher | "Pool im PSRAM" with the free PSRAM |
| Letzter Neustart | power connected, software restart (e.g. after an update), crash, watchdog or **brownout** |
| WLAN beim Start | duration and signal strength, or the failure reason |
| WLAN jetzt | network, signal strength and IP address |
| Standort | city with coordinates (0.0000 means: not found yet) |
| Letzter erfolgreicher Abruf | how long ago the last successful request per data source was (weather, DWD pollen, pollen/air, DWD warnings, radar, biowetter) |
| Update | installed and latest known version, last check |
| Letzte /api/ampel-Anfrage | how long ago the [WetterAmpel](WetterAmpel) last reported (normally 30 s at most) |

Below are the events, newest first. Successful requests are **not** listed one by one (the log would fill up quickly); they appear as a time in the header instead. Failures are listed with their reason:

| Entry | Meaning |
|---|---|
| `[Boot] v1.6.2, Neustart-Grund: …` | start with the restart reason |
| `[WLAN] verbunden nach 1.6 s, Signal -61 dBm` | Wi-Fi is up |
| `[WLAN] Versuch … fehlgeschlagen: …` / `Verbindung beim Start fehlgeschlagen, Einrichtungsmodus …` | Wi-Fi not reached, with reason; the portal opens next |
| `[Start] mDNS: wettercubeplus.local`, `[Start] Web-UI laeuft: http://…/` | name and web interface are reachable (with "mDNS konnte nicht gestartet werden" only via IP address) |
| `[Portal] Einrichtungsmodus offen …` | the setup portal is on |
| `[Geo] Suche 'Berlin'` / `Gefunden: 52.5200, 13.4050` | the city was found |
| `[Geo] Fehlgeschlagen für '…': kein Treffer` / `HTTP …` / `JSON-Fehler` | city name not found (umlauts? typo?) or no connection |
| `[Wetter] HTTP-Fetch fehlgeschlagen: Code 503 (freeHeap=…) …` | weather request failed; the beginning of the server's answer follows. A second try comes after 3 s, then after 60 s |
| `[Wetter] JSON-Parse fehlgeschlagen: …` | the response could not be parsed |
| `[Pollen] DWD-Abruf fehlgeschlagen: HTTP …` / `DWD JSON-Fehler` / `DWD-Region … nicht gefunden` | DWD pollen forecast (3-day values) |
| `[Pollen] Open-Meteo-Abruf fehlgeschlagen: HTTP …` / `JSON-Fehler` | pollen and air-quality data (Open-Meteo) |
| `[Warnungen] DWD-Abruf fehlgeschlagen: HTTP …` / `JSON-Fehler` | DWD weather warnings |
| `[Biowetter] DWD-Abruf fehlgeschlagen …` / `Zone … nicht gefunden` | biowetter |
| `[Radar] Abruf fehlgeschlagen …` / `PNG-Fehler …` / `zu wenig PSRAM …` | the radar image could not be loaded or decoded |
| `[Config] gespeichert` / `Standort geaendert: …` | changes made through the web interface |
| `[Sicherung] … Einstellungen wiederhergestellt, Neustart` | settings restored from a backup |
| `[Update] Pruefung: installiert …, verfuegbar …` / `Pruefung fehlgeschlagen …` | version check, see [Updates](Updates-OTA) |
| `[Update] Neue Version verfuegbar: …` | a newer update is available |
| `[OTA] Lade …`, `… Bytes geschrieben, Neustart` / `Fehler: …` | update running, finished or failed |
| `[Rechner] geoeffnet, Speicher frei: …` | calculator opened (memory needed) |

**Typical values (operation):** lowest heap level well above 100 KB, PSRAM peak about 1.4 MB of 8 MB.

### Common problems

| Problem | Cause and remedy |
|---|---|
| Cube shows the **setup mode** although Wi-Fi was configured | "WLAN-Verbindung fehlgeschlagen": the credentials are still saved. Is the router reachable? Is 2.4 GHz Wi-Fi active? The cube retries by itself every 60 seconds. The reason is in `/log` under "WLAN beim Start" |
| "Bitte den WetterCube konfigurieren" | The settings are empty (e.g. after "erase device" in the web installer). Repeat the first setup |
| Glitches after plugging in | Suspect power supply/cable: does `/log` say "Letzter Neustart: BROWNOUT"? Use a supply of at least 5 V / 2 A and a short cable |
| Wi-Fi reason "Netzwerk nicht gefunden" | Name misspelled, router too far away or only 5 GHz active |
| Wi-Fi reason "Passwort?" | Wrong password: enter it again via the portal |
| Update icon does not appear | It only appears when a **newer** version is released, and only on the main screen. In the web interface "Auf Updates prüfen" forces an immediate check |
| Update aborts with "download error" | GitHub Pages sometimes serves the new firmware only after a few minutes. Wait a moment and retry |
| Weather values stand still | Look at `/log`: fetch errors are listed there with the heap level. The lowest levels show whether memory was tight |
| Traffic light always shows the same color | Check "Letzte /api/ampel-Anfrage" in `/log`: well above 30 s means the light is not reporting (check Wi-Fi or the device) |
| Touch is off | Hold a finger on the display while powering on and re-calibrate |
