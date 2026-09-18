# Lokales Setup

Die Web-App läuft normalerweise auf
[GitHub Pages](https://maxhambi.github.io/Lager-etiket/) — komplett im
Browser, ohne Installation. Diese Seite beschreibt, wie du sie **lokal**
betreibst, und was du für die **CLI** brauchst.

## Variante 1: Live-Tool nutzen (ohne Installation)

[GitHub Pages](https://maxhambi.github.io/Lager-etiket/) öffnen, Passwort
eingeben, loslegen. details: [[Login und Passwortschutz]].

## Variante 2: Web-App lokal betreiben

Da die App zu 100 % offline im Browser läuft, genügt ein einfacher
statischer Server:

1. Repository klonen und Abhängigkeiten installieren:
   ```bash
   git clone https://github.com/MaxHambi/Lager-etiket.git
   cd Lager-etiket
   npm install -g pnpm    # falls pnpm fehlt
   pnpm install
   pnpm build
   ```
2. Einen statischen Server im Web-Paket starten, z. B.:
   ```bash
   npx serve packages/web
   # oder: python -m http.server 8080 --directory packages/web
   ```
3. Im Browser `http://localhost:3000` (bzw. den Port des Servers) öffnen.

**Wichtig:** Die App muss über `http://…` geladen werden, nicht per
`file://` — sonst blockiert der Browser das Laden von Vorlagen und
Konfigurationsdateien.

## Variante 3: Entwicklung

Wer am Code arbeiten will:

```bash
pnpm install
pnpm dev:web      # Web-App mit Watch-Build
pnpm dev:cli      # CLI im Stub-Modus (Änderungen sofort ausführbar)
pnpm test         # Testsuite
pnpm build        # Produktions-Build aller Pakete
```

Benötigt wird **Node.js ≥ 24** und **pnpm**. Weitere Details für
Beitragende: `CONTRIBUTING.md` im Repository.

## CLI nutzen

Für die Kommandozeilen-Erzeugung siehe [[CLI]] — die Installation aus
Variante 2 deckt die CLI mit ab.

## Nach dem Setup

- Erste Schritte: [[Schnellstart]]
- Eigene Vorlagen: [[Vorlagen und Einträge]]
- Einstellungen: [[Konfiguration]]
