# Lagerplatz-Barcode-Generator — Benutzerhandbuch

Willkommen im Benutzerhandbuch für die **Anwendung** des Werkzeugs.
Hier findest du alles, was du zum täglichen Arbeiten brauchst — keine
Entwickler-Themen (dafür siehe README und `docs/` im Repository).

## Seiten

| Seite | Inhalt |
|---|---|
| **[[Schnellstart]]** | In 5 Minuten zum ersten Schild (Web-App) |
| **[[Vorlagen und Einträge]]** | PNG-Vorlagen vorbereiten, Eintragslisten pflegen |
| **[[Konfiguration]]** | Alle Einstellungen im Formular und in config.json |
| **[[Vorschau und Erzeugung]]** | Einzelvorschau, Stapel-Lauf, ZIP-Download |
| **[[Login und Passwortschutz]]** | Entsperren, Sitzung, Passwort-Änderung (für Admins) |
| **[[Protokoll und Fehlerbehebung]]** | Log verstehen, typische Fehler lösen |
| **[[Lokales Setup]]** | Web-App lokal betreiben, ohne GitHub Pages |
| **[[CLI]]** | Schilder per Kommandozeile erzeugen (`lager generate` …) |
| **[[FAQ]]** | Häufig gestellte Fragen und Antworten |

## Zwei Wege zum fertigen Schild

| | **Web-App** | **CLI** |
|---|---|---|
| Für | tägliche Arbeit im Lager | Automatisierung, Batch-Skripte |
| Start | [GitHub Pages](https://maxhambi.github.io/Lager-etiket/) öffnen | `lager generate --start 01A01 --end 01A12 --out output` |
| Eingabe | Formular, Vorlagen-Galerie, .txt-Liste | Argumente, .txt-Liste |
| Ausgabe | Thumbnails + ZIP-Download | PNG-Dateien in einem Ordner |
| Details | [[Schnellstart]] | [[CLI]] |

Beide Wege nutzen **dieselbe Rendering-Engine** (Code 128 via
[etiket](https://github.com/productdevbook/etiket)) — ein Lagerplatz sieht
in der Web-App und aus der CLI pixelidentisch aus.

## Das Wichtigste in einem Satz

Vorlage laden → Lagerplätze eintragen → Vorschau prüfen → „Alle Schilder
erzeugen" → als ZIP herunterladen und drucken.

## Gültige Regeln nicht vergessen

- Das Werkzeug läuft **komplett offline** — keine Internetverbindung nötig.
- **Doppelte Einträge brechen die Erzeugung ab** (bewusst, damit nie zwei
  Schilder mit demselben Barcode entstehen).
- In tatsächlicher Größe drucken, **nicht** „An Seite anpassen".
- Vor großen Läufen immer erst 2–3 Testschilder prüfen
  (idealerweise mit einem echten Scanner).
- Das Tool merkt sich Theme, Overlay-Modus und die letzte Vorlage im
  Browser — beim nächsten Start ist alles wie du es verlassen hast.
