# Vorschau und Erzeugung

## Einzelvorschau (Karte „4 Vorschau")

Bevor du hunderte Schilder erzeugst, prüfe **einen** Eintrag:

1. Eintrag im Auswahlfeld wählen (gefüllt aus der Eintragsliste).
2. Optional: **„Zielbereich einzeichnen"** — eine gestrichelte Linie
   zeigt, in welchem Bereich der Barcode zentriert wird.
3. **„Vorschau erzeugen"** klicken.

**Prüfen:**

- Barcode vollständig im Zielbereich, nichts läuft über die Vorlage.
- Klartext unter dem Barcode lesbar.
- Keine Überlappung mit Logos/Linien der Vorlage.
- Protokoll zeigt Position und Größe des Barcodes in Pixeln.

Die gestrichelte Linie nutzt die Akzentfarbe des aktiven Designs.

## Alle Schilder erzeugen (Karte „5 Erzeugen")

1. **„Alle Schilder erzeugen"** klicken (aktiv, sobald eine Vorlage
   geladen ist und mindestens ein gültiger Eintrag existiert).
2. Der Fortschrittsbalken zeigt den Lauf; jede erzeugte Datei steht im
   Protokoll („Erstellt: …").
3. Enthält die Liste doch ein Duplikat, bricht der Lauf sofort mit
   Zeilennummern ab — die Liste korrigieren und erneut starten.
4. Fehler bei einzelnen Einträgen (z. B. unkodierbare Zeichen) stehen im
   Protokoll und stoppen den Lauf nicht — die restlichen Schilder
   werden normal erzeugt.

## Ergebnisse verwalten (Karte „6 Ergebnisse")

- Jedes fertige Schild erscheint als Thumbnail mit Dateinamen.
- **↓** lädt ein einzelnes PNG herunter.
- Ein neuer Lauf ersetzt die bisherigen Ergebnisse.

## ZIP herunterladen

**„Alle als ZIP herunterladen"** packt alle Schilder des letzten Laufs in
`lagerplatz-schilder.zip` (unkomprimiert gespeichert, nur gebündelt).

## Drucken — die Regeln

1. **In tatsächlicher Größe drucken**, nie „An Seite anpassen" /
   „an Rahmen anpassen".
2. Die DPI-Metadaten im PNG sorgen dafür, dass Druckprogramme die
   physische Größe korrekt übernehmen.
3. Ruhezonen nicht überkleben oder laminieren, ohne zu prüfen.
4. Vor dem Großlauf: [[Protokoll und Fehlerbehebung]] und die
   Produktionsprüfung in der Haupt-README beachten (Scanner-Test unter
   realer Beleuchtung, auf dem echten Material).
