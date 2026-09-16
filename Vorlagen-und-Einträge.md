# Vorlagen und Einträge

## PNG-Vorlage vorbereiten

Die Vorlage ist das fertige Etiketten-Design als PNG; der Barcode wird
später auf einem freien Bereich davon zentriert.

**Anforderungen an die Vorlage:**

- PNG-Format, weißer/heller Bereich für den Barcode.
- Der Bereich hinter dem Barcode muss frei von Linien, Logos oder Mustern
  sein — besonders die **Ruhezonen** links und rechts vom Barcode
  (freier Rand) dürfen nicht überlagert werden, sonst scannert das Schild
  nicht mehr zuverlässig.
- Vorlage nicht beschnitten oder mit Transparenz an kritischen Stellen
  laden; problematische Dateien vorher normalisieren (dazu
  `konvertieren.mjs` in der Haupt-README).

**Hochladen:** Karte „1 Vorlage" → Dropzone anklicken oder PNG
hineinziehen. Die Vorschau zeigt Dateiname und Pixelgröße.

## Zielbereich festlegen

Der Zielbereich bestimmt, **wo** auf der Vorlage der Barcode landet
(Einstellungen in Karte „3 Konfiguration", Details: [[Konfiguration]]):

- **Automatisch** (Häkchen gesetzt): Der Bereich füllt alles ab den
  Koordinaten „Links/Oben" bis zum Vorlagenrand — passt sich an
  jede Vorlagengröße an.
- **Manuell**: „Zielbereich automatisch" abwählen und „Breite/Höhe"
  fest eintragen — sinnvoll, wenn der Barcode nur in einer bestimmten
  Ecke stehen soll.
- **Feinjustierung**: „Verschiebung X/Y" (auch negativ) oder
  „Max. Breite/Höhe (%)" verkleinern.

Ob die Platzierung stimmt, zeigt die Vorschau mit eingezeichnetem
Zielbereich ([[Vorschau und Erzeugung]]).

## Eintragslisten pflegen

**Format** (UTF-8-Textdatei, z. B. `eintraege.txt`):

```text
# Kommentarzeilen beginnen mit #
01A01
01A02
02B05
```

Regeln:

| Regel | Wirkung |
|---|---|
| Ein Lagerplatz pro Zeile | Jede Zeile wird zu einem Schild |
| Führende Nullen bleiben erhalten | `01A01` bleibt `01A01` |
| Leerzeilen werden ignoriert | — |
| Zeilen mit `#` sind Kommentare | werden übersprungen |
| **Doppelte Einträge = Abbruch** | Fehlermeldung nennt beide Zeilennummern; kein Schild wird doppelt erzeugt |

**Workflow für neue Vorlage + Liste:** Erst mit 2–3 Testeinträgen
probieren, Vorschau und (idealerweise) Scanner-Prüfung — erst dann den
vollständigen Bestand erzeugen.
