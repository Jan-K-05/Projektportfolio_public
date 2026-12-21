[← Bewässerungssteuerung](Bewaesserungssteuerung.md)　 /　 [Alle Projekte](../README.md)

# Firmware – ESPHome

Die Bewässerungssteuerung läuft mit ESPHome. Als Hardware wird ein DFRobot FireBeetle 2 ESP32-E mit dem ESP-IDF-Framework eingesetzt.

## Konfiguration

- Ventilausgänge: GPIO18, GPIO13, GPIO14, GPIO26, GPIO25, GPIO4, GPIO17 und GPIO16
- Neustartverhalten: Alle Ventilausgänge sind mit `ALWAYS_OFF` konfiguriert.
- RS12-Regensensor: GPIO36, invertiertes Digitalsignal mit 1 s Einschalt- und 10 s Ausschaltverzögerung
- Durchflusssensor: GPIO35, `pulse_meter` mit einem vorläufigen Umrechnungsfaktor von 1/660 L pro Impuls. Die Kalibrierung steht noch aus
- Temperatursensor: GPIO34, ADC mit 47-kΩ-Referenzwiderstand und einer in der Firmware hinterlegten NTC-Kalibrierreferenz von 50 kΩ
- Kommunikation: WLAN, MQTT-Discovery, OTA-Updates und Fallback-Access-Point

## Geplante Weiterentwicklung

Der Bewässerungscontroller verbindet sich derzeit per WLAN mit dem MQTT-Broker. Das [Funkgateway](Funkgateway.md) unterstützt bereits ESP-NOW und MQTT. Die Übertragung von Ventilbefehlen und die Rückmeldung des Ventilzustands müssen noch zusammen mit dem Bewässerungscontroller getestet werden.

Zusätzlich sind eine lokale Begrenzung der Ventillaufzeit und eine Absicherung der gleichzeitig aktiven Ausgänge direkt auf dem Controller vorgesehen. Bisher werden entsprechende Regeln hauptsächlich in Home Assistant umgesetzt.

---

[Hardware](Hardware.md)　 ·　 [Home Assistant](Home-Assistant.md)　 ·　 [Zurück zur Bewässerungssteuerung](Bewaesserungssteuerung.md)
