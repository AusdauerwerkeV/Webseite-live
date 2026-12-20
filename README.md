# Ausdauerwerk e.V. – Produktionswebsite

Dieses Repository veröffentlicht die Website für die neue Vereinsdomain:

<https://www.ausdauerwerk-ev.de>

Die Website wird mit Astro erstellt und über GitHub Pages veröffentlicht. Dieses Repository ist bewusst getrennt vom Vorschau-Repository:

- `AusdauerwerkeV/Webseite`: Vorschau unter <https://ausdauerwerkev.github.io/Webseite/>
- `AusdauerwerkeV/Webseite-live`: Produktionswebsite für die eigene Domain

## Veröffentlichung

Die Produktionswebsite wird nicht bei jedem Push veröffentlicht. Der aktuelle Stand wird aus dem Vorschau-Repository `AusdauerwerkeV/Webseite` manuell übernommen.

So veröffentlichst du eine neue Version:

1. Änderungen im Repository `AusdauerwerkeV/Webseite` lokal prüfen.
2. Die freigegebenen Änderungen auf den Branch `main` von `AusdauerwerkeV/Webseite` hochladen.
3. In `AusdauerwerkeV/Webseite-live` unter **Actions** den Workflow **Publish production website** öffnen.
4. **Run workflow** auswählen und den Workflow auf `main` starten.
5. Warten, bis der Workflow erfolgreich abgeschlossen ist.

Der Workflow baut den aktuellen Stand aus `main` des Vorschau-Repositorys und veröffentlicht ihn auf GitHub Pages.

## Domain und DNS

Die Website ist für die Domain `www.ausdauerwerk-ev.de` eingerichtet.

Beim Domain-Anbieter muss für `www` ein CNAME-Eintrag gesetzt sein:

```text
Name/Host: www
Typ: CNAME
Ziel: ausdauerwerkev.github.io
```

In `Webseite-live` unter **Settings → Pages** sind folgende Einstellungen hinterlegt:

- Source: **GitHub Actions**
- Custom domain: `www.ausdauerwerk-ev.de`
- Enforce HTTPS: nach erfolgreicher DNS-Prüfung aktivieren

GitHub prüft den DNS-Eintrag automatisch. Die DNS-Weitergabe kann einige Minuten bis zu 24 Stunden dauern. Sobald die Prüfung erfolgreich ist, stellt GitHub das HTTPS-Zertifikat bereit. Danach kann **Enforce HTTPS** aktiviert werden.

## Lokal starten

Voraussetzung ist Node.js 22.23.4 oder neuer.

```powershell
npm.cmd install
npm.cmd run dev
```

Die lokale Vorschau ist unter <http://localhost:4321> erreichbar.

Vor einer Veröffentlichung mindestens prüfen:

```powershell
npm.cmd run build
```

## Hinweise

- Nur freigegebene Inhalte in das Repository übernehmen.
- Keine Zugangsdaten, Zugriffstoken oder vertraulichen Mitgliederdaten einchecken.
- Die Produktionswebsite wird bewusst manuell veröffentlicht, damit Änderungen zuvor im Vorschau-Repository geprüft und mit dem Vorstand diskutiert werden können.
