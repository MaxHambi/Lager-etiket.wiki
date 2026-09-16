# Lagerplatz-Barcode-Generator — Benutzerhandbuch

Willkommen im Benutzerhandbuch für die **Anwendung** des Werkzeugs.
Hier findest du alles, was du zum täglichen Arbeiten brauchst — keine
Entwickler-Themen (dafür siehe README und `docs/ARCHITECTURE.md` im Repository).

## Seiten

| Seite | Inhalt |
|---|---|
| **[[Schnellstart]]** | In 5 Minuten zum ersten Schild |
| **[[Vorlagen und Einträge]]** | PNG-Vorlagen vorbereiten, Eintragslisten pflegen |
| **[[Konfiguration]]** | Alle Einstellungen im Formular und in config.json |
| **[[Vorschau und Erzeugung]]** | Einzelvorschau, Stapel-Lauf, ZIP-Download |
| **[[Login und Passwortschutz]]** | Entsperren, Sitzung, Passwort-Änderung (für Admins) |
| **[[Protokoll und Fehlerbehebung]]** | Log verstehen, typische Fehler lösen |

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
