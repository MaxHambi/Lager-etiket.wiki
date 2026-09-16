# Login und Passwortschutz

Das Werkzeug ist clientseitig verschlüsselt: Ohne korrektes Passwort
existiert die Anwendungslogik gar nicht im Klartext auf der Seite.

## Entsperren

1. Seite öffnen → Begrüßungsbildschirm erscheint.
2. Das **Login-Fenster** („Zugang bestätigen") liegt darüber.
3. Passwort eingeben → **Entsperren**.

- **Falsches Passwort:** rote Meldung „Falsches Passwort. Bitte erneut
  versuchen.", das Feld leert sich. Einfach erneut versuchen.
- **Richtiges Passwort:** das Fenster schließt sich und das Werkzeug ist
  einsatzbereit ([[Schnellstart]]).

## Sitzung — nicht bei jedem Reload tippen

Die Entsperrung gilt **pro Browser-Tab bis zum Schließen**:

- Seite neu laden (F5) → sofort wieder im Werkzeug, ohne Passwort.
- Tab schließen und neu öffnen → Passwort wird erneut verlangt.
- In einem neuen Tab/Privatfenster → Passwort wird erneut verlangt.

Das ist bewusst so: Der Zugriff ist an die geöffnete Sitzung gebunden.

## Für Admins: Passwort festlegen / ändern

Das Passwort steht **nirgends im Code** — es wird beim Build angegeben
und verschlüsselt damit die gesamte Anwendungslogik (AES-256-GCM,
PBKDF2-Schlüsselableitung).

**GitHub Pages (Live-Seite):**

1. Repository → *Settings → Environments → github-pages* →
   *Environment secrets* → `APP_PASSWORD`.
2. Wert setzen (oder ändern) — das ist das Passwort der Live-Seite.
3. Beim nächsten automatischen Deploy (Push auf `master`) bzw. manuell
   über *Actions → Update GitHub Pages → Run workflow* wird die Seite
   mit dem neuen Passwort gebaut.
4. Danach gilt: **neues** Passwort im Browser (ggf. Tab schließen, damit
   keine alte Sitzung dazwischenfunkt).

**Lokal (geschützter Build):**

```powershell
node build.mjs --password "DeinPasswort"
```

Ohne Passwort-Parameter entsteht ein unverschlüsselter Entwicklungs-Build
(kein Login) — nur für die Entwicklung verwenden.

**Grenze des Schutzes (ehrlich gesagt):** Der Schutz verhindert die
Nutzung ohne Passwort zuverlässig — aber nach dem Entsperren liegt die
Logik im Browserspeicher des jeweiligen Nutzers. Es ist eine Türschloss-
Lösung, kein Tresor.
