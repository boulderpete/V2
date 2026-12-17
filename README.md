# Rundenlauf Live-Tracker v2 (mit persönlicher Handy-Clientseite für Teilnehmer)

Mehrplatzfähige Web-App für einen Rundenlauf mit **persönlicher Smartphone-Clientseite je Teilnehmer**, **VP-Kiosk-Ansicht**, **Echtzeit-Datenbank**, **öffentlicher Live-Rangliste**, **PIN-geschützter Verwaltung** und **Excel-Export (`.xlsx`)**.

## Neu in Version 2: Persönliche Handy-Seite für jeden Teilnehmer (`runner.html`)
- **Strikte Einzel-Berechtigung:** Jeder angemeldete Läufer erhält automatisch einen kryptografisch eindeutigen Direktlink (`/r/<token>`), einen **QR-Code** sowie einen **6-stelligen Teilnehmer-Code** für `/mobil`.
- **Nur eigene Runden loggbar:** Auf seiner Handy-Seite sieht und bucht der Teilnehmer **ausschließlich seine eigenen Runden & Rundenzeiten** – das Buchen für andere Läufer ist über diese Clientseite technisch ausgeschlossen.
- **Kombinierter Echtzeit-Zähler (VP + Handy):** Läufer können wahlweise am Verpflegungspunkt (VP) auf ihren Namen klicken **oder** alternativ auf ihrem eigenen Smartphone tippen. Beide Wege buchen live auf dasselbe Rundenkonto in der zentralen Datenbank (inkl. geräteübergreifendem Doppelklick-Schutz und Quellen-Kennzeichnung `VP` / `Handy` im Rundenprotokoll).
- **QR-Startkarten drucken & scannen:** In der Verwaltung (`PIN: 1234`) kannst du jedem Läufer bei der Anmeldung vor 08:00 Uhr seinen QR-Code direkt auf dem Bildschirm zum Abscannen zeigen oder über **„QR-Startkarten drucken“** fertige Handzettel für alle Teilnehmer ausdrucken.
- **Optionaler Schutz der VP-Sammelliste:** Auf Wunsch kann die große Sammel-Liste in den Einstellungen exklusiv auf autorisierte VP-Rechner beschränkt werden, sodass Smartphones immer nur die Live-Rangliste und den eigenen `/mobil`-Zugang nutzen.

---

## Enthaltene Dateien im Repository
- `package.json` – Node.js-Konfiguration (`express`, `pg`, `qrcode`)
- `server.js` – Backend-Server mit PostgreSQL-Anbindung (plus lokalem JSON-Fallback), Echtzeit-Sync (SSE) und getrennten Endpunkten für VP, Teilnehmer-Handys und Admin
- `index.html` – Hauptanwendung (VP-Sammelliste, öffentliche Live-Rangliste, PIN-geschützte Verwaltung)
- `runner.html` – Persönliche Smartphone-Clientseite für Teilnehmer (`/mobil` & `/r/:token`)
- `render.yaml` – Render.com Blueprint für Web Service + PostgreSQL-Datenbank
- `.gitignore`

---

## Import in GitHub & Update auf Render.com

1. **ZIP-Datei entpacken:** Entpacke `rundenlauf-live-tracker-github-v2.zip` auf deinem Computer.
2. **In GitHub hochladen:**
   - Öffne dein GitHub-Repository → **`Add file`** → **`Upload files`**.
   - Ziehe alle entpackten Dateien (`package.json`, `server.js`, `index.html`, `runner.html`, `render.yaml`, `README.md`) in das Fenster und klicke auf **`Commit changes`**.
3. **Render.com Deployment:**
   - Bestehende Render-Services aktualisieren sich nach dem GitHub-Commit automatisch (inkl. automatischer Datenbank-Migration für bestehende Läufer).
   - Für eine Neuinstallation: Auf [dashboard.render.com](https://dashboard.render.com) **`New +` → `Blueprint`** wählen und das GitHub-Repository verbinden.
