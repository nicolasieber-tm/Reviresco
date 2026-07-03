# Reviresco Center – Webseiten-Skizze

Interaktiver OnePager (Entwurf) für das Reviresco Center Lenzburg, inkl.
Terminbuchungs-Wizard (Angebot → Thema → Datum/Zeit → Kontaktdaten → Bestätigung).

> Hinweis: Dies ist eine **Skizze**. Die Terminbuchung ist ein Dummy ohne echte
> Kalender-Anbindung. Kundenstimmen sind Platzhalter. Bilder werden aktuell vom
> Live-Server reviresco-center.ch geladen.

## Lokal starten

```bash
npm start
# -> http://localhost:3000
```

Es werden keine externen Pakete benötigt (reiner Node-Static-Server).

## Auf GitHub pushen

Im Projektordner (`reviresco/`):

```bash
git init
git add .
git commit -m "Reviresco Skizze"
git branch -M main
git remote add origin https://github.com/nicolasieber-tm/Reviresco.git
git push -u origin main
```

Falls das Repo schon Commits hat: `git pull --rebase origin main` vor dem Push,
oder bei einem leeren Repo direkt pushen.

## Auf Railway hosten

1. Auf [railway.app](https://railway.app) → **New Project** → **Deploy from GitHub repo**.
2. Repo `nicolasieber-tm/Reviresco` auswählen.
3. Railway erkennt Node automatisch (Nixpacks) und startet mit `npm start`.
   Der Server bindet an die von Railway gesetzte Umgebungsvariable `PORT`.
4. Unter **Settings → Networking → Generate Domain** eine öffentliche URL erzeugen.

Kein Build-Schritt und keine zusätzliche Konfiguration nötig.

## Dateien

- `index.html` – die komplette Skizze (HTML/CSS/JS in einer Datei)
- `server.js` – minimaler statischer Server für Railway
- `package.json` – Start-Script `npm start`
