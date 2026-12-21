[← Alle Projekte](../README.md)　 /　 05 von 07　 /　 Eigenentwicklung　 /　 [PDF öffnen](../Funkgateway.pdf)

# Funkgateway

**ESP32-S3 · ESP-IDF · FreeCAD · MQTT**

Meine Fensterkontakte senden über Bluetooth Low Energy, der Saugroboter benötigt ein 2,4-GHz-WLAN. Über ein Waveshare ESP32-S3-ETH binde ich beide in mein lokales Netzwerk ein.

**Mein Beitrag** · Ich habe die Funkanbindung an Home Assistant eingerichtet und ein Gehäuse für die Wandmontage in FreeCAD entworfen.

## Umsetzung

![Gehäuse und Deckel von innen](../Bilder/gehaeuse.png)

Das Unterteil misst 85 × 38 × 27 mm. Ich habe die Platine so angeordnet, dass sich Netzwerk- und USB-Kabel nach der Wandmontage von unten anschließen lassen. Der Deckel rastet an den Seiten ein. Die Stifte auf seiner Innenseite halten die Platine in Position.

### Vom Fensterkontakt zum Grundriss

1. Ein Shelly-BLU-Kontakt sendet seinen Zustand per Bluetooth. Das Gateway empfängt die Funktelegramme, ohne für jeden Kontakt eine dauerhafte Verbindung aufzubauen.
2. Die Firmware liest unterstützte BTHome-Daten aus. Neben dem Öffnungszustand können dazu Batteriestand und Helligkeit gehören.
3. Über Ethernet gelangen die Meldungen zum MQTT-Broker auf meinem [Homeserver](Homeserver.md). Home Assistant ordnet sie dem jeweiligen Fenster zu und zeigt den Zustand im Grundriss an. Dort sind auch die Benachrichtigungsregeln hinterlegt.

<details>
<summary>Netzwerkaufbau anzeigen</summary>

![Funkverbindungen des Gateways über Bluetooth, WLAN und ESP-NOW sowie die Weiterleitung über Ethernet](../Bilder/funkverbindungen.png)

</details>

**Saugroboter.** Der ESP32 stellt ein eigenes 2,4-GHz-WLAN bereit. Über das Dashboard kann ich den verbundenen Ultenic D10 zuordnen und die lokale Weiterleitung prüfen. So kann Home Assistant den Roboter aus dem kabelgebundenen Netzwerk erreichen. Die Steuerbefehle für den Roboter laufen über die lokale Geräteintegration.

## Projektstand

Das Gateway verbindet die Fensterkontakte und den Saugroboter mit Home Assistant. Die Firmware unterstützt außerdem ESP-NOW. Für die [Bewässerungssteuerung](Bewaesserungssteuerung.md) steht der gemeinsame Test mit dem Ventilcontroller noch aus.

## Gehäusekonstruktion

| Bauteil | Ausführung |
|---|---|
| Unterteil | 85 × 38 × 27 mm, mit Aussparungen für die Anschlüsse an der Unterseite |
| Deckel | Seitliche Rastnasen zum Verschließen des Gehäuses |
| Haltestifte | Fixieren die Leiterplatte bei aufgesetztem Deckel |

[Unterteil und Innenseite des Deckels in voller Größe ansehen](../Bilder/gehaeuse.png?raw=true)

Die Abbildung zeigt die neuere Variante des Unterteils.

---

[← Dual-Slope-Wandler](Fuellstandsmessung.md)　 ·　 [Übersicht](../README.md)　 ·　 [Bewässerungssteuerung →](Bewaesserungssteuerung.md)
