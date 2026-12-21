[← Alle Projekte](../README.md)　 /　 03 von 06　 /　 Hochschulprojekt　 /　 [PDF öffnen](../Werkstueckpruefung.pdf)

# Werkstückprüfung

**Siemens S7-1500 · TIA Portal V20 · SCL**

Die Prüfstation MPS6 soll ein Werkstück von MPS5 übernehmen, seine Tiefe prüfen und es anschließend an MPS7 weitergeben.

**Mein Beitrag** · Gemeinsam mit meinem Projektpartner habe ich die SPS-Steuerung programmiert und den Ablauf an der Station getestet.

## Umsetzung

Drei Lichtschranken erfassen das Werkstück am Eingang, in der Mitte und am Ausgang des Förderbands. In der Mitte hält das Band für die Messung an. Am Bandende wartet die Steuerung auf die Freigabe von MPS7.

<details>
<summary>Ablaufplan der MPS6 von der Teileanforderung bis zur Übergabe an MPS7</summary>

Im Automatikbetrieb lösen die Sensorsignale die nächsten Schritte aus. Im manuellen Betrieb wartet die Steuerung an den markierten Übergängen zusätzlich auf die Starttaste.

**Legende** · LS = Lichtschranke · ML = Meldeleuchte · Q1 und Q2 = Leuchtenausgänge

[![Schrittkette der MPS6 mit Lichtschranken, Messung und Werkstückübergabe](../Bilder/mps6-ablaufplan.png)](../Bilder/mps6-ablaufplan.png)

</details>

### Prüfung der Bauteiltiefe

Bei der Kalibrierung übernimmt die Steuerung den Sollwert. Untere und obere Abweichung lassen sich unabhängig voneinander einstellen. Liegt die gemessene Tiefe genau auf einem Grenzwert, gilt das Werkstück noch als in Ordnung.

![Prüfbereich und Toleranzgrenzen](../Bilder/toleranz.png)

<details>
<summary>SCL-Ausschnitt zur Toleranzprüfung</summary>

Das Signal <code>n_i_o</code> steht für „nicht in Ordnung“.

![SCL-Ausschnitt zum Vergleich von Messwert, Sollwert und Toleranzen](../Bilder/mps6-scl.png)

</details>

## Ergebnis

Wir haben den Weg vom Anfordern des Werkstücks bis zur Übergabe an die Folgestation getestet. Die SPS ordnet die Werkstücke anhand des eingestellten Toleranzbereichs ein und zählt beide Gruppen getrennt.

---

[← Roboter und Handhabung](Roboterzelle.md)　 ·　 [Übersicht](../README.md)　 ·　 [Dual-Slope-Wandler →](Fuellstandsmessung.md)
