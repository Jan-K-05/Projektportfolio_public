[← Alle Projekte](../README.md)　 /　 04 von 07　 /　 Hochschulprojekt　 /　 [PDF öffnen](../Fuellstandsmessung.pdf)

# Dual-Slope-Wandler

**MATLAB · Simulink · Simscape Electrical**

Wie lässt sich der Füllstand eines Fasses als Binärzahl darstellen? Im Modell bildet ein veränderlicher Widerstand das Sensorsignal nach. Ein Dual-Slope-Analog-Digital-Umsetzer (ADU) wandelt die Messspannung in einen 3-Bit-Wert um.

**Mein Beitrag** · Ich habe das gesamte Modell in Simulink und Simscape selbst erstellt, von der analogen Messschaltung über die Taktsteuerung bis zur Füllstandsanzeige.

## Umsetzung

Die vorgegebene Biegung verändert über den k-Faktor den Widerstand im Messkreis. Ein Differenzverstärker bereitet die Spannung für die Wandlung auf.

1. **Integrieren.** Nach dem Rücksetzen integriert die Schaltung die Messspannung über acht Takte.
2. **Zurückintegrieren.** Die Schaltung wechselt auf eine Referenzspannung mit entgegengesetzter Wirkung. Ein Zähler erfasst die Takte bis zur Rückkehr auf null.

![Prinzipdarstellung mit acht Integrationstakten und fünf Rückintegrationstakten](../Bilder/dual-slope.png)

*Die Skizze zeigt das Prinzip anhand von fünf Rückintegrationstakten.*

### Schaltung in Simulink

[![Dual-Slope-ADU mit Messbrücke, Integrator, Taktsteuerung, Zähler und 3-Bit-Ausgabe](../Bilder/dual-slope-simulink.png)](../Bilder/dual-slope-simulink.png)

[Schaltbild in voller Größe öffnen](../Bilder/dual-slope-simulink.png?raw=true)

## Ergebnis

Rechts im Simulink-Screenshot ist die Binärzahl `101` zu sehen. Sie entspricht dem Dezimalwert 5. Damit schaltet die Auswertung den Ausgang „Fass voll“ ein.

| Dezimalwert | Binärausgabe | Füllstandsanzeige |
|---|---|---|
| 0–2 | `000` bis `010` | leer |
| 3–4 | `011` bis `100` | halbvoll |
| 5–7 | `101` bis `111` | voll |

---

[← Werkstückprüfung](Werkstueckpruefung.md)　 ·　 [Übersicht](../README.md)　 ·　 [Funkgateway →](Funkgateway.md)
