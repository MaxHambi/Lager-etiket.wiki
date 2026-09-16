# Konfiguration

Alle Einstellungen befinden sich in Karte **„3 Konfiguration"**. Sie
entsprechen 1:1 der `config.json` — Import/Export hält Browser-Tool und
PowerShell-Werkzeug synchron.

## Barcode-Aussehen

| Feld | Bedeutung |Typischer Wert |
|---|---|---|
| Balkenhöhe (px) | Höhe der Barcode-Balken | 180 |
| Strichbreite (px) | Dicke eines einzelnen Moduls | 4 |
| Rand (px) | Innenabstand rund um Barcode + Text | 20 |
| Schriftgröße (px) | Klartext unter dem Barcode | 54 |
| Textabstand (px) | Abstand Balken ↔ Klartext | 6 |
| Farbe | Balken + Klartext (Hex) | `#000000` |
| Schriftart | Klartext-Schriftfamilie | Consolas/monospace |

## Zielbereich (Platzierung auf der Vorlage)

| Feld | Bedeutung |
|---|---|
| Links / Oben (px) | Obere linke Ecke des Zielbereichs auf der Vorlage |
| Breite / Höhe (px) | Größe des Zielbereichs — **deaktiviert bei „Zielbereich automatisch"** (füllt dann bis zum Vorlagenrand) |
| Max. Breite / Höhe (%) | Wie viel Prozent des Zielbereichs der Barcode maximal einnehmen darf; der Barcode wird nur **verkleinert**, nie vergrößert |
| Verschiebung X / Y (px) | Feinjustierung nach rechts/unten (auch negativ) |

## Erweiterte Platzierung

Aufklappen „Erweiterte Platzierung" für Max.-Prozente und Verschiebung —
die Felder wirken relativ, passen sich also automatisch an, wenn sich der
Zielbereich ändert.

## Ausgabe

| Feld | Bedeutung | Standard |
|---|---|---|
| Dateiname-Präfix | Vorangestellter Text, z. B. `lagerplatz_01A01.png` | `lagerplatz_` |
| DPI (Metadaten) | Auflösung im PNG — wichtig für exaktes Druckformat | 300 |

## config.json laden / exportieren / zurücksetzen

- **Exportieren**: Speichert die aktuellen Formularwerte als
  `config.json` — identisch zum Format von `barcode.ps1`/`barcode.mjs`.
- **Laden**: Spielt eine `config.json` ein (z. B. eine pro Vorlage, wie
  `config-MV-C.json`).
- **Zurücksetzen**: Formular auf Standardwerte (und das Zielbereichs-
  Autopräfix wieder aktiv).

Typische Feld-Zuordnung „Was will ich ändern?":

| Wunsch | Einstellung |
|---|---|
| Größere Balken | Balkenhöhe ↑ |
| Größerer Klartext | Schriftgröße ↑ |
| Barcode kleiner relativ zum Zielbereich | Max. Breite/Höhe (%) ↓ |
| Barcode weiter nach unten/rechts | Verschiebung Y / X ↑ |
| Barcode nur in einer Ecke | „Zielbereich automatisch" abwählen, Breite/Höhe setzen |
| Andere Dateinamen | Dateiname-Präfix ändern |
| Anderes Druckformat | DPI ändern |

Nach jeder Änderung: [[Vorschau und Erzeugung]] prüfen, bevor der
vollständige Bestand läuft.
