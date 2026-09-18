# Vorschau und Erzeugung

## Einzelvorschau (Karte „4 Vorschau")

Bevor du hunderte Schilder erzeugst, prüfe **einen** Eintrag:

1. Im Einzelfeld (Karte „2") einen Lagerplatz eingeben — oder im
   Mehrfach-Modus den ersten Eintrag der ersten Unterkategorie nutzen.
2. Optional: **„Zielbereich einzeichnen"** — eine gestrichelte Linie
   zeigt, in welchem Bereich der Barcode zentriert wird. Der Modus wird
   gemerkt und beim nächsten Start wiederhergestellt (siehe
   [[Konfiguration]] → Gespeicherte Einstellungen).
3. **„Vorschau erzeugen"** klicken.
4. **Klick auf das Bild** öffnet die **Großansicht** (Lightbox) —
   praktisch, um kleine Details zu prüfen. Schließen per Klick auf eine
   freie Stelle, das × oder die Taste **Esc**.

**Prüfen:**

- Barcode vollständig im Zielbereich, nichts läuft über die Vorlage.
- Klartext unter dem Barcode lesbar.
- Keine Überlappung mit Logos/Linien der Vorlage.
- Protokoll zeigt Position und Größe des Barcodes in Pixeln.

Die gestrichelte Linie nutzt die Akzentfarbe des aktiven Designs.

## Alle Schilder erzeugen (Karte „5 Erzeugen")

1. **„Alle Schilder erzeugen"** klicken (aktiv, sobald eine Vorlage
   gewählt ist und mindestens ein gültiger Eintrag bzw. Bereich existiert).
2. Der Fortschrittsbalken zeigt den Lauf; jede erzeugte Datei steht im
   Protokoll („Erstellt: …"). Bei mehreren **Unterkategorien** werden
   alle Bereiche nacheinander abgearbeitet — jede mit ihrer gewählten
   Konfiguration.
3. Enthält die Eingabe doch ein Duplikat (auch über Unterkategorien
   hinweg), bricht der Lauf sofort mit einer Meldung ab — korrigieren
   und erneut starten.
4. Fehler bei einzelnen Einträgen (z. B. unkodierbare Zeichen) erscheinen
   im Protokoll als **verständliche deutsche Meldung mit Lösungshinweis**
   (z. B. „Zeichen an Position 3 ist kein ASCII — die installierte
   etiket-Version kodiert es nicht in den Barcode…") und stoppen den Lauf
   nicht — die restlichen Schilder werden normal erzeugt.
5. Fehlt die Config-Datei einer Unterkategorie (im Dropdown gewählt,
   aber nicht hinterlegt), greift automatisch die globale Konfiguration;
   eine Warnung erscheint im Protokoll.

## Ergebnisse verwalten (Karte „6 Ergebnisse")

- Jedes fertige Schild erscheint als Thumbnail mit Dateinamen.
- **Klick auf das Thumbnail** öffnet die Großansicht (Lightbox).
- **↓** lädt ein einzelnes PNG herunter.
- Ein neuer Lauf ersetzt die bisherigen Ergebnisse.

## ZIP herunterladen

**„Alle als ZIP herunterladen"** (der bewusst **große** Button) packt alle
Schilder des letzten Laufs in `lagerplatz-schilder.zip` (unkomprimiert
gespeichert, nur gebündelt).

## Drucken — die Regeln

1. **In tatsächlicher Größe drucken**, nie „An Seite anpassen" /
   „an Rahmen anpassen".
2. Die DPI-Metadaten im PNG sorgen dafür, dass Druckprogramme die
   physische Größe korrekt übernehmen.
3. Ruhezonen nicht überkleben oder laminieren, ohne zu prüfen.
4. Vor dem Großlauf: [[Protokoll und Fehlerbehebung]] und die
   Produktionsprüfung in der Haupt-README beachten (Scanner-Test unter
   realer Beleuchtung, auf dem echten Material).

## Gleiches Ergebnis in der CLI

Wer die Erzeugung automatisieren will, nutzt die [[CLI]]: `lager generate`
erzeugt aus denselben Einträgen und derselben Konfiguration **pixelgleiche**
Schilder — beide Wege teilen sich die Rendering-Engine (etiket, Code 128).
