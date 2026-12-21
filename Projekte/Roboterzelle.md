[← Alle Projekte](../README.md)　 /　 02 von 07　 /　 Hochschulprojekt　 /　 [PDF öffnen](../Roboterzelle.pdf)

# Roboter und Handhabung

**CIROS Studio · Montage- und Handhabungstechnik**

Für eine Übung in Montage- und Handhabungstechnik habe ich einen fiktiven Transportweg entworfen. Ziel war, dass drei Roboter Werkstücke aufnehmen, übergeben und an der vorgesehenen Stelle ablegen.

**Mein Beitrag** · Ich habe das Szenario selbst entwickelt, die Anlage in CIROS Studio aufgebaut und die Roboterbewegungen und Abläufe in MELFA BASIC V programmiert.

## Umsetzung

![Handhabungsübung in CIROS mit drei Robotern und Rundschalttisch](../Bilder/ciros.png)

Ein Farbsensor erkennt rote und blaue Werkstücke auf dem Förderband. Der erste Roboter legt jedes Werkstück auf den Rundschalttisch. Je nach Farbe dreht sich der Tisch zur Entnahmeposition des zweiten oder dritten Roboters.

### Ablage der roten Werkstücke

Fünf Laserscanner überwachen jeweils einen Platz auf dem Ablagetisch. Der zweite Roboter wählt einen freien Platz aus. Sobald alle fünf Plätze belegt sind, entfernt die Simulation die Werkstücke und der Ablauf kann von vorn beginnen.

![Zwei rote Werkstücke auf dem Ablagetisch mit fünf überwachten Positionen](../Bilder/ablage.png)

## Ergebnis

Die Simulation zeigt das Zusammenspiel der drei Roboter im manuellen und automatischen Betrieb. Der zweite Roboter legt rote Teile auf dem Tisch ab. Der dritte übernimmt die blauen Teile. Er prüft die Farbe nicht erneut und ist deshalb darauf angewiesen, dass die roten Teile zuvor entnommen wurden.

---

[← Antrieb im Schnitt](Antrieb.md)　 ·　 [Übersicht](../README.md)　 ·　 [Werkstückprüfung →](Werkstueckpruefung.md)
