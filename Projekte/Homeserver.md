[← Alle Projekte](../README.md)　 /　 07 von 07　 /　 Eigenentwicklung　 /　 [PDF öffnen](../Homeserver.pdf)

# Homeserver

**Home Assistant OS · Mosquitto · MQTT**

Wenn ich ein Fenster öffne, sehe ich das im Grundriss in Home Assistant. Im selben System lege ich fest, wann und wie lange der Garten bewässert wird. Dafür habe ich einen älteren Laptop als Homeserver eingerichtet.

**Mein Beitrag** · Ich habe Home Assistant zunächst in VirtualBox betrieben und später Home Assistant OS direkt auf dem Laptop installiert. Ich habe Mosquitto als MQTT-Broker eingerichtet und in Home Assistant den Grundriss, die Zeitpläne und die Benachrichtigungen erstellt.

## Wie die Geräte zusammenarbeiten

[![Der Homeserver verbindet das Funkgateway über Ethernet und die Bewässerungssteuerung über WLAN mit Mosquitto. Die direkte ESP-NOW-Verbindung ist noch offen.](../Bilder/signalwege.png)](../Bilder/signalwege.png?raw=true)

Mosquitto verteilt die Nachrichten zwischen den Geräten und Home Assistant. Der Bewässerungscontroller verbindet sich dafür zurzeit selbst per WLAN mit dem Broker. Die gestrichelte Verbindung zeigt den geplanten Funkweg über das Gateway.

### Vom Fensterkontakt zum Grundriss

Öffne ich ein Fenster, sendet der Kontakt seinen Zustand per Bluetooth Low Energy. Mein [Funkgateway](Funkgateway.md) liest das BTHome-Telegramm aus und überträgt den Wert über Ethernet an Mosquitto. Home Assistant ordnet die Meldung dem Fenster zu, aktualisiert den Grundriss und prüft, ob eine Benachrichtigung fällig ist.

Für den Saugroboter hat das Gateway eine andere Aufgabe. Es stellt das 2,4-GHz-WLAN bereit. Home Assistant steuert den Roboter über die lokale Geräteintegration. Die Befehle laufen dabei nicht über Mosquitto.

### Vom Zeitplan zum Magnetventil

Bei der [Bewässerungssteuerung](Bewaesserungssteuerung.md) laufen die Zeitpläne auf dem Server. So läuft ein geplanter Start von Ventil 1 ab.

1. Zum eingestellten Zeitpunkt prüft Home Assistant die Freigabe. Die Automatik muss aktiv sein, „Heute überspringen“ muss ausgeschaltet sein und die Regensperre darf den Start nicht blockieren.
2. Ist die eingestellte Höchstzahl aktiver Ventile erreicht, wartet die Automation, bis ein anderes Ventil schließt. Danach prüft sie die Freigabe erneut.
3. Home Assistant sendet den Einschaltbefehl über MQTT und startet den Timer für Ventil 1. Der ESP32 schaltet die 12-V-Spule über die MOSFET-Stufe auf meiner Leiterplatte.
4. Sobald der Timer abläuft, sendet Home Assistant den Ausschaltbefehl. Ob tatsächlich Wasser geflossen ist, muss ich später mit dem kalibrierten Durchflusssensor prüfen.

<details>
<summary>Dashboard und Stand des Tests</summary>

<img src="../Bilder/bewaesserung-dashboard.png" alt="Beim Softwaretest zeigt das Dashboard Ventil 1 und Ventil 6 als eingeschaltet an" width="300">

Im Softwaretest zeigt das Dashboard Ventil 1 und Ventil 6 als eingeschaltet an. Die Zeitpläne und die manuelle Bedienung habe ich erprobt. Der hydraulische Test aller acht Ventile steht noch aus.

[Automationen und Timer in Home Assistant](Home-Assistant.md) · [Ein- und Ausgänge des ESP32](Firmware.md) · [Schaltplan und Leiterplatte](Hardware.md)

</details>

## Nächster Schritt

Ich möchte den Bewässerungscontroller über ESP-NOW mit dem Funkgateway verbinden. Damit könnte der ESP32 im Garten auch ohne eigene WLAN-Verbindung mit dem Homeserver kommunizieren. Die Zeitpläne sollen dabei in Home Assistant bleiben.

Das Gateway unterstützt ESP-NOW bereits. Als Erstes will ich mit Ventil 1 prüfen, ob der Schaltbefehl über das Gateway ankommt und der ESP32 den Ausgangszustand über denselben Weg zurückmeldet. Eine lokale Laufzeitbegrenzung auf dem ESP32 ist ebenfalls geplant, damit das Ventil bei einer Verbindungsunterbrechung selbstständig abschaltet.

---

[← Bewässerungssteuerung](Bewaesserungssteuerung.md)　 ·　 [Übersicht](../README.md)　 ·　 [Antrieb im Schnitt →](Antrieb.md)
