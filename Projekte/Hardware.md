[← Bewässerungssteuerung](Bewaesserungssteuerung.md)　 /　 [Alle Projekte](../README.md)

# Hardware und PCB-Entwicklung

## Grundlage
Schaltplan und Leiterplattenlayout der Bewässerungssteuerung wurden mit KiCad erstellt. Die folgende Bauteilübersicht basiert auf der Stückliste des aktuellen Leiterplattenprojekts.

| Bauteil | Anzahl | Wert / Typ |
|---|---:|---|
| Mikrocontroller | 1 | DFRobot FireBeetle 2 ESP32-E |
| Leistungstransistoren Q1–Q8 | 8 | IRLZ44N |
| Freilaufdioden D1–D8 | 8 | 1N4007 |
| Gate-Widerstände | 8 | 300 Ω |
| Weitere Widerstände | 10 + 1 + 1 | 10 kΩ, 20 kΩ, 47 kΩ |
| DC/DC-Wandler | 1 | TRACO TSR2-2450N |
| Sicherung | 1 | 5 A |
| Puffer-/Entstörkondensatoren | 6 | 4 × 100 nF, 470 µF / 25 V, 100 µF / 10 V |

Die aktuelle Pinbelegung steht in der [Beschreibung der Firmware](Firmware.md).

## Sensoren
- RS12-Regensensor: GPIO36, invertiertes Digitalsignal
- YF-B7-Durchflusssensor: GPIO35, Impulsmessung mit derzeit 660 Impulsen pro Liter als Näherungswert
- NTC-Wassertemperatur: GPIO34, ADC mit Widerstands- und NTC-Umrechnung

## Bilddokumentation

KiCad-Schaltplan

<img src="../Bilder/bewaesserung-schaltplan.png" alt="Schaltplan der Bewässerungssteuerung" width="540">

Leiterplattenlayout

<img src="../Bilder/bewaesserung-pcb-layout.png" alt="PCB-Layout in KiCad" width="540">

Teilbestückter Prototyp – Vorderseite

<img src="../Bilder/bewaesserung-pcb.png" alt="Leiterplattenoberseite mit ESP32" width="380">

Leiterplattenrückseite – nachträgliche Anpassung des Regensensorsignals

<img src="../Bilder/bewaesserung-pcb-rueckseite.png" alt="Leiterplattenrückseite mit zusätzlichem Widerstand" width="380">

## Bestückungsstand und Anpassung des Regensensors

Die gefertigte Leiterplatte ist bislang teilweise bestückt. Der FireBeetle-Controller ist montiert. Spannungsversorgung und Sensoranschlüsse sind aufgebaut. Von acht vorgesehenen Ventilstufen ist bislang eine bestückt. Die vollständige Bestückung und die Prüfung unter realen Wasserdrücken stehen noch aus, da die Gartenleitungen und Verteiler noch nicht fertiggestellt sind.

Beim Regensensor RS12 zeigte sich bei der Inbetriebnahme, dass das Ausgangsverhalten des Sensors von der in der Anleitung beschriebenen Open-Collector-Schaltung abweicht. Da diese Abweichung bei den ersten Tests nicht erkannt wurde, war eine Anpassung der bereits gefertigten Leiterplatte erforderlich. Dazu wurde auf der Leiterplattenrückseite ein zusätzlicher Widerstand zwischen Regensignal und GND angebracht. Die Pegelanpassung an den ESP32 erfolgt über einen Spannungsteiler. Die elektrische Funktion dieser Anpassung wurde erfolgreich geprüft. Der zusätzliche Widerstand ist als dauerhafte Lösung vorgesehen; eine erneute Fertigung der Leiterplatte ist derzeit nicht geplant. Die Änderung ist auf dem Foto der Leiterplattenrückseite erkennbar und wurde noch nicht in die KiCad-Dateien übernommen.

## Entwicklungsablauf
1. Anforderungen an die Bewässerungszonen und die Ventillasten festlegen
2. Schaltplan und Bauteilauswahl in KiCad ausarbeiten
3. Leiterplattenlayout für Leistungs- und Sensorsignale erstellen
4. Leiterplatte fertigen lassen, teilweise bestücken und elektrisch prüfen
5. Controller mit ESPHome und Home Assistant verbinden

## Noch ausstehende Arbeiten

- Die restlichen sieben Ventilstufen bestücken und prüfen
- Den Durchflusssensor unter realen Bedingungen kalibrieren
- Die Temperaturmessung kalibrieren
- Die dauerhaft vorgesehene Anpassung des Regensensors in den KiCad-Dateien dokumentieren
- Die gesamte Bewässerung nach Fertigstellung der Gartenleitungen hydraulisch testen
- Die geplanten lokalen Sicherheitsfunktionen ergänzen und erproben

Das [Funkgateway](Funkgateway.md) unterstützt ESP-NOW und Ethernet. Der gemeinsame Test mit der Bewässerungssteuerung steht noch aus.

---

[Firmware](Firmware.md)　 ·　 [Home Assistant](Home-Assistant.md)　 ·　 [Zurück zur Bewässerungssteuerung](Bewaesserungssteuerung.md)
