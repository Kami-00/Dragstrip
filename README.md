# Dragstrip – Zeitnahme für Spielzeugauto-Rennbahnen

Modulare, günstige Zeitnahme für Diecast-Rennbahnen (passend z. B. für orange Hot-Wheels-Bahnen und breite Mehrspurbahnen).
ESP32, 3D-Druck, eigene Platinen, Verbindung aller Geräte über normale LAN-Kabel (RJ45) in beliebiger Länge.

> Status: **Konzeptphase.** Noch keine Hardware, keine Firmware. Dieses Dokument sammelt alle Ideen und Entscheidungen.

---

## Ziele

- Einfach und günstig, mit 3D-Drucker und eigenen Platinen (Bestückung bei JLCPCB) in kleiner Serie baubar (erste Serie: 8 Anlagen)
- Ein Baukasten für alle Bahntypen und 2–6 Spuren
- Nichts an der Bahn verändern: alle Sensoren messen **von der Seite**
- Zeitzettel wie beim echten Dragrennen (Reaktionszeit, Zwischenzeiten, Endzeit, Geschwindigkeit)

## Systemübersicht

```
                         WLAN (nur zum Handy)
                               │
[Startbox] ══RJ45══ [Zwischenstation] ══RJ45══ … ══RJ45══ [Ziel]
 Master,                (optional, beliebig viele)
 Webseite
```

| Gerät | Aufgabe |
|---|---|
| **Startbox** | Ampel, Freigabe pro Spur (Servo), eine Start-Lichtschranke pro Spur, Start-Taster, Spieler-Taster, Webseite, Drucker, Bus-Master |
| **Ziel A – Mittelsteg** | Für orange Einzelbahnen: Sensorblock im Spalt zwischen zwei Bahnen, Display-Front darüber. 2 Spuren pro Ziel, für 4/6 Spuren 2–3 Ziele |
| **Ziel B – Portal** | Für breite Mehrspurbahnen ohne Spalt: Brücke über die Bahn, verschiebbare Sensor-Finger auf den Trennstegen, Displays oben. Bis 6 Spuren |
| **Zwischenstation** | Sensoren für Zwischenzeiten (Time Slip), wird einfach ins Kabel eingeschleift |

## Kommunikation – alles über RJ45

Nur die Startbox hat WLAN. Zwischen den Geräten gibt es **keinen Funk**.

### RJ45-Belegung (kein Ethernet!)

| Pins (Adernpaar) | Signal |
|---|---|
| 1 / 2 | **GO** / GND – exakter Startzeitpunkt (Ampel grün), Open-Drain |
| 4 / 5 | **RS485** A / B – Daten |
| 3 / 6 | +5 V |
| 7 / 8 | GND |

⚠️ Buchsen beschriften: **nicht in Switch/Router stecken** (PoE kann die Elektronik zerstören).

### Prinzip

- **GO als Zeitnullpunkt:** Jedes Gerät erfasst seine Sensorereignisse lokal in µs. Die Startbox schaltet die Start-Lichtschranken schon vor dem Countdown scharf und speichert auch Ereignisse vor GO. Zeiten vor GO sind negativ.
- **RS485 nur für Daten:** Nach dem Lauf fragt die Startbox (Master) jedes Gerät der Reihe nach ab („Station 3, deine Zeiten?“). Keine Kollisionen, Daten sind nicht zeitkritisch.
- **Adressen per 4-fach-DIP-Schalter:**
  - 0 = Startbox
  - 1–3 = Ziele (Spuren 1–2 / 3–4 / 5–6) oder Portal
  - 4–15 = Zwischenstationen (Reihenfolge ergibt sich automatisch aus den Zeiten)
- Beim Einschalten scannt die Startbox alle Adressen und zeigt die gefundenen Geräte auf der Webseite.
- Verkabelung als Kette (jedes Gerät hat 2 parallele RJ45-Buchsen). 120-Ω-Abschluss per Jumper am ersten und letzten Gerät.
- Strom über das Kabel; jede Basis-Platine hat zusätzlich USB-C zur Einspeisung vor Ort, falls viele Geräte an einer Kette hängen.

### Freigabe pro Spur und Wertung

- Die Startbox speichert je Spur den Freigabebefehl an den Servo und die erste Unterbrechung der Start-Lichtschranke als zwei Zeitpunkte. Die Lichtschranke markiert die Abfahrt, sobald das Auto den Strahl erreicht.
- **Reaktionszeit** = Abfahrt − Grün. Im 2-Spieler-Modus zählt damit der gemessene Start des Autos.
- **Frühstart** = Abfahrt vor Grün → rote Lampe, Spur disqualifiziert.
- **ET (Endzeit)** = Ziel − Abfahrt. Zwischenzeiten laufen ebenfalls ab Abfahrt.
- **Sieger** = erstes gültig gestartetes Auto im Ziel, gemessen ab Grün.
- **Gemessene Startverzögerung** = Abfahrt − Freigabebefehl. Die Startbox kann diesen Wert für den Mechaniktest anzeigen.
- Eine bereits beim Scharfschalten blockierte Lichtschranke verhindert den Start und meldet die betroffene Spur. Fehlt bei einem Zieleinlauf das Startsignal, wird die Spur mit Messfehler geführt und erhält keine ET oder Platzierung.

## WLAN und Webseite (nur Startbox)

- **Werkseinstellung: eigenes WLAN** („Dragstrip-N“, mit Passwort), Seite unter `192.168.4.1`
- **Optional Heimnetz:** Zugangsdaten auf der Einstellungsseite eintragen → erreichbar unter `http://dragstrip.local`
- Ziel-Display zeigt beim Einschalten kurz die IP-Adresse (Fallback, falls `.local` nicht aufgelöst wird)
- Heimnetz nicht erreichbar → nach ~20 s zurück ins eigene WLAN
- Start-Taster beim Einschalten 5 s halten → WLAN-Einstellungen zurücksetzen

### Funktionen der Webseite

- Start-Knopf (ersetzt eine Fernbedienung)
- Zeitzettel des letzten Laufs, Liste der Läufe, **CSV-Download** (für Excel)
- Drucken-Knopf + „automatisch drucken“ (nur sichtbar, wenn Drucker erkannt)
- Einstellungen: Modus, Ampel-Typ, Anzahl Spuren, Anzeige (Zeit / Rang / Geschwindigkeit), Sensorabstand, Maßstab für km/h, Spurnamen, Display-Helligkeit, WLAN

## Rennmodi (Firmware)

- **Automatik:** Start-Taster oder Webseite → Countdown → alle Spuren gleichzeitig frei
- **2 Spieler:** Jeder Spieler hat einen Taster und gibt sein Auto bei Grün selbst frei; Reaktionszeit zählt
- **Gegen den Computer:** Eine Spur gibt der Computer frei, mit zufälliger Reaktionszeit und gelegentlichem Frühstart
- **Ampel:** Pro-Tree (alle Gelb gleichzeitig, 0,5 s → Grün) oder Sportsman-Tree (Gelb nacheinander im 0,5-s-Takt)
- **Spurzahl:** 2, 4 oder 6; auch nur ein Teil der Spuren befahrbar

## Zeitzettel (Time Slip)

Zwischenstationen werden im gleichen Verhältnis zur Bahnlänge platziert wie auf einer echten Viertelmeile:

| Messpunkt | Anteil der Strecke |
|---|---|
| 60 ft | 4,5 % |
| 330 ft | 25 % |
| 1/8 Meile | 50 % |
| 1000 ft | 76 % |
| Ziel (ET + Geschwindigkeit) | 100 % |

- Anzeige auf der Webseite, optional Ausdruck auf 58-mm-Thermodrucker (TTL, ESC/POS) an der Startbox
- 7-Segment-Displays zeigen ET und Geschwindigkeit, nach dem Lauf optional im Wechsel die Zwischenzeiten
- Geschwindigkeit = Sensorabstand (z. B. 50 mm) / Zeit zwischen zwei Sensoren, optional × 64 für „Maßstabs-km/h“

## Sensoren

- **Start:** Eine IR-Durchlichtschranke pro Spur mit Sender und Empfänger an den Seiten der Rampe. Der Strahl liegt unmittelbar vor der Fahrzeugfront in der Halteposition und außerhalb der Bewegungsbahn der Klappe bzw. Halte-Pins. Die Halter sitzen seitlich am Druckteil. Position und Höhe werden mit verschiedenen Autos getestet.
- **Ziel und Zwischenstation:** Seitlich messende Reflexsensoren, ohne Gegenstück und ohne Änderung der Bahn.
- Die Reflexsensoren schauen **von der Mitte nach außen** (Mittelsteg) bzw. vom Trennsteg in die Spur (Portal-Finger) → jeder Sensor sieht nur seine Spur, kein Übersprechen
- Sensorgehäuse darf **nicht über die Fahrfläche ragen** (sonst springen die Autos)
- Pro Spur 2 Sensoren im Abstand von 50 mm am Ziel (Zeit + Geschwindigkeit), 1 Sensor an Zwischenstationen
- Zwei Varianten der Reflexsensor-Platine mit **identischem Stecker** (5V, GND, OUT1, OUT2, Open-Collector):
  - **Indoor:** ITR8307 / TCRT5000 + LM393-Komparator + Trimmer (günstig, stört bei Sonnenlicht)
  - **Outdoor:** TSSP4038 + IR-LED, 38 kHz moduliert per 555 auf der Platine (unempfindlich gegen Fremdlicht)
- Firmware sperrt jeden Sensor nach einem Ereignis ~100 ms (gegen Doppelauslösung an Fenstern o. ä.)

## Startbox-Mechanik

- Elektronik in eigener Box, Freigabe-Module per Servokabel angesteckt
- **Ein Servo pro Spur** (MG90S, Metallgetriebe) – nötig für den 2-Spieler-Modus; im Automatik-Modus öffnen alle im selben PWM-Takt
- Freigabe als austauschbares Druckteil:
  - **Klappe:** quer vor der Spur, unten gelagert, Servo direkt auf der Drehachse; klappt nach vorne und liegt offen bündig als Übergang zur Bahn (1,5–2 mm dünn). Anschläge mit Moosgummi gegen Zurückfedern
  - **Halte-Pins:** flache Bauweise (Mechanik noch offen)
- Schräge Startrampe mit Führungsrippen, Verbinderlasche zur Bahn am Ende
- Ampel aus WS2812-LEDs (1 GPIO), Servowinkel als Konstanten in der Firmware
- Geschätzte Öffnungsdauer der Klappe nach dem Freigabebefehl: ~50-100 ms. Die Zeitnahme nutzt die gemessene Abfahrt pro Spur.

## Platinen (4 Designs)

| Platine | Inhalt | Verwendung |
|---|---|---|
| **Basis** | ESP32-S3-MINI-1, 2× RJ45, RS485-Transceiver (SP3485), 3,3-V-Regler, DIP-Adresse, Abschluss-Jumper, USB-C, Stecker für Sensoren / Displays / Servos / Ampel / Taster / Drucker | Startbox, Ziel A, Ziel B, Zwischenstation |
| **Sensor** | 2 Reflexsensoren + Komparator, Indoor- oder Outdoor-Variante | Ziel und Zwischenstation, klein genug für Portal-Finger |
| **Display 2-spurig** | 4× 7-Segment 0,56″ 4-stellig + 4× TM1637 (SMD); pro Spur oben Zeit, darunter Geschwindigkeit | Ziel A: 1×, Portal: 1–3× |
| **Freigabe** | evtl. keine Platine nötig (nur Servostecker) | Startbox |

- Ein ESP-Typ, **eine Firmware** für alle Geräte; Rolle über DIP-Adresse
- Die Basis-Platine reserviert in der Startbox je Spur einen Eingang für die Start-Lichtschranke (bis zu 6).
- ESP32-S3 statt C3, weil das Portal für 6 Spuren ~26 GPIOs braucht
- SMD-Teile von JLCPCB bestücken lassen; von Hand nur RJ45, Sensoren, Stiftleisten

## Pakete

| Paket | Inhalt |
|---|---|
| **Grundpaket** | Startbox mit 2 Freigabe-Modulen und 2 Start-Lichtschranken + Ziel (A oder B) |
| + weitere Spur | Freigabe-Modul + Start-Lichtschranke; Ziel A: je 2 Spuren ein weiteres Ziel; Portal: Sensor-Finger + Display |
| + Zwischenstation | Basis-Platine + Sensoren + Gehäuse |
| + Spieler-Taster | 2 Taster mit Kabel, 3,5-mm-Klinke |
| + Outdoor-Sensoren | Sensor-Platinen in TSSP-Variante |
| + Pin-Start | flaches Freigabe-Druckteil |
| + Thermodrucker | 58-mm-TTL-Drucker im Gehäuse + 9-V-Netzteil |

LAN-Kabel in passender Länge besorgt man selbst.

### Grobe Kosten (Schätzung, ungeprüft)

| | € |
|---|---|
| Startbox | ~12 |
| Ziel A | ~13 |
| Netzteil | ~3 |
| Filament (~150 g) | ~3 |
| **Grundpaket** | **~30** |
| Zwischenstation | ~5 |
| Thermodrucker + Netzteil | ~20 |

## Fahrplan

1. **Steckbrett-Test:** Musterteile bestellen, Bahn vermessen, prüfen ob seitliche Reflexsensoren alle Autos zuverlässig erkennen (größtes Risiko)
2. **Startrampe drucken:** Klappe, Winkel und Übergang zur Bahn einstellen. Start-Lichtschranken mit verschiedenen Autos prüfen und Abfahrt vor und nach Grün testen.
3. **Platinen (KiCad) + Firmware**
4. **2 Prototypen** bei JLCPCB (je 5 Platinen, bestückt), komplett testen inkl. 4 Spuren und Zwischenstationen
5. **Serie** (8 Anlagen)

## Offene Punkte

- [ ] Bahnmaße: Spaltbreite zwischen Bahnen, Höhe Fahrfläche, Höhe Bahnrand
- [ ] Maße der Trennstege bei Breitbahnen (Platz für Sensor-Finger?)
- [ ] Reichweite der Reflexsensoren über den Bahnrand bei schmalen / schwarzen Autos
- [ ] Mechanik der Halte-Pins
- [ ] Wie viele Geräte ohne eigene Einspeisung an einer Kette laufen
- [ ] Druckermodell testen (ESC/POS-Kompatibilität)
- [ ] TSSP4038: Dauerträger erlaubt oder Burst-Betrieb nötig?
- [ ] `.local`-Auflösung auf älteren Android-Handys
