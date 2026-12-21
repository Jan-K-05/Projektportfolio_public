[← Alle Projekte](../README.md)　 /　 06 von 07　 /　 Eigenentwicklung　 /　 [PDF öffnen](../Bewaesserungssteuerung.pdf)

# Bewässerungssteuerung

**KiCad · ESPHome · Home Assistant**

Für meinen Garten möchte ich bis zu acht Bewässerungszonen unabhängig voneinander steuern und die Laufzeiten zentral in Home Assistant einstellen.

**Mein Beitrag** · Ich habe die Schaltung und das Leiterplattenlayout in KiCad entworfen, den Prototyp teilweise bestückt und die Zeitsteuerung eingerichtet.

## Umsetzung

<img src="../Bilder/bewaesserung-pcb.png" alt="Teilbestückte Platine mit ESP32 und einer Ventilstufe" width="370">

Der ESP32 schaltet die Magnetventile über acht vorgesehene MOSFET-Stufen. Auf meinem [Homeserver](Homeserver.md) verwaltet Home Assistant die Zeitpläne und übermittelt Schaltbefehle per MQTT. Für die Überwachung habe ich Anschlüsse für Regen-, Temperatur- und Durchflusssensoren vorgesehen.

### Test der Zeitsteuerung

<img src="../Bilder/bewaesserung-dashboard.png" alt="Home Assistant zeigt Ventil 1 und Ventil 6 als eingeschaltet" width="300">

*Das Dashboard zeigt die Schaltzustände der Software. Im Test sind Ventil 1 und Ventil 6 eingeschaltet. Auf der Platine ist bisher nur eine Ventilstufe bestückt.*

### Anpassung am Regensensor

Bei der Inbetriebnahme verhielt sich der Ausgang des Regensensors anders als erwartet. Auf der Rückseite der Leiterplatte habe ich einen zusätzlichen Widerstand zwischen Signalleitung und Masse eingebaut und die Anpassung elektrisch geprüft.

[Foto der Platinenrückseite mit dem zusätzlichen Widerstand](../Bilder/bewaesserung-pcb-rueckseite.png)

## Projektstand

Die manuelle Steuerung und die Zeitpläne sind softwareseitig erprobt. Die vollständige Bestückung, die Kalibrierung des Durchflusssensors und der hydraulische Test aller acht Ventile stehen noch aus.

## Technische Dokumentation

[Hardware](Hardware.md) · [Firmware](Firmware.md) · [Home Assistant](Home-Assistant.md)

<details>
<summary>Systemaufbau, Schaltplan und weitere Entwicklungsschritte</summary>

### Systemübersicht

![Verbindung von Sensoren, ESP32, Ventilen und Home Assistant](../Bilder/systemaufbau.png)

**Entwicklungsziele**

- Lokale Steuerung ohne zwingende Cloud-Anbindung
- Individuell schaltbare Bewässerungszonen
- Messwerterfassung zur Überwachung und späteren Regelung
- Zeitsteuerung und zentrale Visualisierung
- Erweiterbarkeit und Schutz gegen Fehlbedienung

### Hardwareentwicklung

Schaltplan und Leiterplattenlayout wurden mit KiCad erstellt. Als Controller dient ein DFRobot FireBeetle 2 ESP32-E. Für die acht Ventile sind jeweils diskrete Low-Side-MOSFET-Stufen vorgesehen.

| Baugruppe | Technische Umsetzung |
|---|---|
| Controller | ESP32-E, WLAN, ESPHome |
| Ventilausgänge | 8 × GPIO 18, 13, 14, 26, 25, 4, 17, 16 |
| Leistungsschalter | IRLZ44N, 300 Ω Gate-Widerstände (gemäß KiCad-Stückliste) |
| Schutz der Ausgänge | Freilaufdiode 1N4007 je Magnetventil |
| Versorgung | 12 V DC für Ventile, DC/DC-Wandler für 5 V |
| Regen | RS12, GPIO36, digitales Signal mit Pegelanpassung |
| Temperatur | NTC, GPIO34 (ADC); Widerstandswerte gemäß Firmware |
| Durchfluss | YF-B7, Impulssignal an GPIO35 |

Zum Einsatz kommen stromlos geschlossene Magnetventile (NC). Bei der Schaltungsauslegung wurden die induktive Last, die GPIO-Pegel, die Strompfade der Ventile sowie die erforderliche Pegelanpassung der Sensorsignale berücksichtigt.

Das Layout berücksichtigt Leistungs- und Logiksignale. Schraubklemmen für externe Komponenten, Stützkondensatoren und Befestigungsbohrungen sind vorgesehen.

<img src="../Bilder/bewaesserung-pcb-layout.png" alt="KiCad-Leiterplattenlayout" width="540">

<img src="../Bilder/bewaesserung-schaltplan.png" alt="KiCad-Schaltplan der Bewässerungssteuerung" width="540">

Weitere technische Einzelheiten: [Hardwaredokumentation](Hardware.md).

### Firmware und Kommunikation

Die Firmware basiert auf ESPHome mit ESP-IDF. GPIO-Ausgänge, Sensoren und Netzwerkkommunikation werden deklarativ konfiguriert. Die Verbindung zum Home-Assistant-Server erfolgt derzeit über WLAN und MQTT.

- Schaltbefehle für die acht Ventile
- Übertragung von Sensor- und Betriebszuständen
- Lokale WLAN-Kommunikation und OTA-Updates
- MQTT-Anbindung an den eigenen Broker

[Alle Ein- und Ausgänge sowie das Verhalten beim Neustart](Firmware.md)

### Home Assistant und Automatisierung

Home Assistant läuft auf einem lokalen Server. Ein MQTT-Broker vermittelt die Kommunikation mit dem ESP32. Über das Dashboard lassen sich Ventile, Sensordaten und Zeitpläne verwalten.

In Home Assistant konfiguriert, aber noch nicht vollständig unter realen Bedingungen geprüft:
- Regensperre mit Sensor- und Wetterinformationen (Funktionstest offen)
- Begrenzung gleichzeitig aktiver Ventile (Standardwert: drei; nur über die vorgesehenen Startpfade)
- Maximale Ventillaufzeit und Konfliktwarnungen (Funktionstest offen)
- Durchflussüberwachung zur Erkennung auffälliger Betriebszustände (Kalibrierung offen)

Details: [Home-Assistant-Dokumentation](Home-Assistant.md).

### Geplante Erweiterungen

Die folgenden Erweiterungen sind für weitere Entwicklungsschritte vorgesehen. Sie sind noch nicht vollständig umgesetzt oder erprobt:

- [Funkgateway](Funkgateway.md): Die Gateway-Firmware unterstützt ESP-NOW und Ethernet. Die Übertragung von Ventilbefehlen und die Rückmeldung des tatsächlichen Schaltzustands müssen noch gemeinsam mit dem Bewässerungscontroller erprobt werden.
- Unabhängige Laufzeitbegrenzung auf dem ESP32: Ergänzend zu den Home-Assistant-Automationen ist eine lokale Abschaltung vorgesehen, falls die Serververbindung ausfällt oder ein Ventil zu lange eingeschaltet bleibt.
- Absicherung aller Schaltwege: Die Begrenzung gleichzeitig geöffneter Ventile soll später auch dann zuverlässig gelten, wenn ein Ausgang direkt und nicht über die vorgesehenen Home-Assistant-Skripte geschaltet wird.
- Robustere Fehlererkennung: Der Durchflusssensor soll kalibriert werden. Zudem ist eine differenzierte Erkennung und Meldung von Sensorfehlern, fehlendem Durchfluss und auffälligem Wasserverbrauch geplant.
- Vollständige Inbetriebnahme: Nach Fertigstellung der Gartenleitungen sind die Bestückung aller acht Ventilstufen, die Prüfung der Sensorik unter realen Bedingungen und die systematische Erprobung der Schutzfunktionen vorgesehen.

</details>

---

[← Funkgateway](Funkgateway.md)　 ·　 [Übersicht](../README.md)　 ·　 [Homeserver →](Homeserver.md)
