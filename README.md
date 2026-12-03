# SketchDriver

Ein Rennspiel für den Browser: Du zeichnest deine Linie mit dem Finger auf die Strecke, und dein Auto fährt sie dann ab. Gefahren wird gegen die KI, gegen die Uhr oder gegen Freunde.

- 20 Strecken, davon 2 mit Brücken-Kreuzungen
- Spielmodi: Einzelrennen, Meisterschaft (4 Cups mit Gold, Silber und Bronze), Zeitrennen, Manuell fahren (gegen KI oder Uhr), Multiplayer auf einem Gerät mit 1, 2 oder 3 Runden
- Im Modus „Manuell fahren“ gibst du rechts Gas und bremst links (am Computer Pfeiltasten); gelenkt wird entlang deiner Linie
- 3D-Grafik mit Wetter, Boost-Feldern und Öl (im Zeitrennen ohne Boost und Öl)
- Läuft im Querformat auf Handy, Tablet und Computer. Lässt sich wie eine App installieren und funktioniert danach auch offline.

## Spielen

**https://DEIN-NAME.github.io/sketchdriver/**

(Ersetze `DEIN-NAME` durch deinen GitHub-Benutzernamen.)

### Als App installieren
- **iPhone/iPad (Safari):** Teilen-Knopf → „Zum Home-Bildschirm“
- **Android (Chrome):** Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“
- **Computer (Chrome/Edge):** Installieren-Symbol rechts in der Adressleiste

## Auf GitHub veröffentlichen (GitHub Pages)

1. Auf https://github.com einloggen und oben rechts **+ → New repository** wählen.
2. Als Namen `sketchdriver` eintragen, **Public** auswählen und auf **Create repository** klicken.
3. Auf der leeren Repository-Seite **„uploading an existing file“** anklicken.
4. Alle Dateien aus diesem Ordner hineinziehen: `index.html`, `manifest.webmanifest`, `sw.js`, die drei PNG-Icons und diese `README.md`. Danach **Commit changes** klicken.
5. **Settings → Pages** öffnen und bei *Source* „Deploy from a branch“ einstellen. Als Branch `main` und den Ordner `/ (root)` wählen, dann **Save**.
6. Nach 1–2 Minuten ist das Spiel unter `https://DEIN-NAME.github.io/sketchdriver/` erreichbar. Diesen Link kannst du mit Freunden teilen.

### Updates
Um eine neue Version zu veröffentlichen, die geänderte `index.html` im Repository hochladen (oder bearbeiten) und committen. Nach ein bis zwei Minuten ist sie online. Wer das Spiel geöffnet hat, sieht die neue Version nach dem nächsten Neuladen. Die installierte App holt sich die neue Version beim nächsten Start mit Internetverbindung automatisch.

## Gut zu wissen
- Bestzeiten, Medaillen und Statistiken werden nur auf dem jeweiligen Gerät im Browser gespeichert. Es gibt keinen Server und kein Konto.
- Der Multiplayer läuft auf einem Gerät: Beide Spieler zeichnen nacheinander auf demselben Bildschirm.

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | Das komplette Spiel (eine Datei, keine weiteren Abhängigkeiten) |
| `manifest.webmanifest` | Name, Icon und Vollbild-Querformat für die Installation als App |
| `sw.js` | Service Worker für die Offline-Nutzung |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App-Icons |
| `.nojekyll` | Sorgt dafür, dass GitHub Pages die Dateien unverändert ausliefert (unsichtbare Datei, optional) |
