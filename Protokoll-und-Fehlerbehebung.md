# Protokoll und Fehlerbehebung

## Protokoll lesen (Karte „7 Protokoll")

Jede Aktion wird mit Zeitstempel und Farbe protokolliert:

| Farbe | Bedeutung | Beispiel |
|---|---|---|
| Grau | Information | „Werkzeug bereit…", „Erstelle ZIP-Archiv…" |
| Grün | Erfolg | „Erstellt: lagerplatz_01A01.png" |
| Gelb | Warnung (Lauf läuft weiter) | „Zielbereich … reicht über die Vorlagengröße … hinaus" |
| Rot | Fehler | „Doppelter Eintrag …", „Vorschau fehlgeschlagen: …" |

**„Protokoll speichern"** lädt das gesamte Protokoll als
`generator-protokoll.txt` herunter — praktisch zur Dokumentation eines
Laufs oder zum Weitergeben bei Fragen.

## Typische Probleme und Lösungen

| Meldung / Symptom | Ursache | Lösung |
|---|---|---|
| „Doppelter Eintrag … in Zeile N (zuerst in Zeile M)" | Dieselbe Platznummer steht zweimal in der Liste | Duplikat entfernen — bewusste Sperre gegen doppelte Schilder |
| „Zielbereich … reicht über die Vorlagengröße … hinaus" (gelb) | Zielbereich passt nicht zur geladenen Vorlage (z. B. andere Vorlage als beim letzten Mal) | [[Konfiguration]]: „Zielbereich automatisch" anwählen oder Links/Oben/Breite/Höhe anpassen |
| „Bitte eine PNG-Bilddatei als Vorlage auswählen." | Falscher Dateityp in die Dropzone gezogen | PNG-Vorlage verwenden |
| „Vorlage konnte nicht geladen werden." | Beschädigtes/exotisches PNG | Datei neu exportieren oder über `konvertieren.mjs` normalisieren (Haupt-README) |
| Vorschau bleibt leer / Barcode „fehlt" | Zielbereich liegt außerhalb der (Test-)Vorlage | Bei kleinen Testbildern Links/Oben auf 0 setzen oder „Zielbereich automatisch" wählen |
| „Falsches Passwort. Bitte erneut versuchen." | Tippfehler oder Passwort wurde geändert | Erneut eingeben; nach Passwort-Wechsel Tab schließen und neu öffnen ([[Login und Passwortschutz]]) |
| Barcode scannt schlecht/nicht | Ruhezonen überlagert, zu klein gedruckt, Kontrast zu gering | In tatsächlicher Größe drucken; Vorlagenbereich hinter dem Barcode frei halten; Testschilder mit echtem Scanner prüfen |
| Schilder fehlen im ZIP | Fehler bei einzelnen Einträgen (rot im Protokoll) | Protokoll prüfen, Einträge korrigieren, Lauf wiederholen |

## Vor dem Großlauf (Checkliste)

1. 2–3 Testschilder erzeugen, darunter kurze **und** lange Platznummern.
2. Dateiname, sichtbarer Klartext und Scanner-Ergebnis vergleichen.
3. In tatsächlicher Größe drucken (nie „An Seite anpassen").
4. Mit den real verwendeten Scannern, unter realer Beleuchtung und auf dem
   echten Material prüfen.
5. Erst dann den vollständigen Bestand erzeugen.
