# IHF Delegates Dashboard 2027

Statisches, responsives Dashboard für GitHub Pages. Die Inhalte liegen in `data.json`.

## Veröffentlichung im GitHub-Konto `j9tj97f89n-ship-it`

1. Neues Repository z. B. `ihf-wm-2027-dashboard` anlegen.
2. `index.html`, `data.json` und `ihf_template_asset.png` in das Stammverzeichnis des Branches `main` hochladen.
3. Unter **Settings → Pages → Build and deployment** `Deploy from a branch`, Branch `main`, Ordner `/ (root)` wählen und speichern.
4. Den von GitHub Pages angezeigten öffentlichen Link in WhatsApp teilen. Der Link bleibt bei Inhaltsupdates gleich.

**Wichtig:** Noch keine Veröffentlichung in deinem Konto erfolgt. GitHub Pages kann öffentlich zugänglich sein. Vor Veröffentlichung personenbezogene Einteilungen und interne Angaben auf Freigabe prüfen.

## Änderungen

- Lehrgang: Array `training`, je Datum ein Objekt.
- Hotels und Hallen: `cities`, jeweilige `hotel`/`arena`-Objekte mit `name`, `address` und optional `website`.
- Zuordnungen: `delegates` mit `pr`, `mr`, `fr` und Ortscodes (`MAG`, `HAN`, `KIE`, `COL`, `MUC`, `STU`).
- Neuigkeiten: `updates`, neue Meldung oben einfügen.
- Stand: `updated` aktualisieren.

Nach Commit der Datei aktualisiert GitHub Pages die veröffentlichte Seite. Eine freie Änderungsnachricht an Copilot kann zur Anpassung der Datei verwendet werden, sofern die neue Version anschließend in das Repository übernommen wird. Ohne GitHub-Anbindung erfolgt kein automatischer Commit.

## Datenstand und Quellen

- IHF Information Letter #3 (09.11.2026), vom Nutzer bereitgestellte PDF, Technical Delegates Seite 2.
- IHF Clothing Schedule, bereitgestellte PDF. Die bildliche Outfit-Zuordnung muss vor verbindlicher Veröffentlichung noch geprüft werden.
- IHF Turnierregularien, bereitgestellte PDF, Abschnitte 1.4, 1.7, 1.8 und 1.9.
- IHF Presentation Template, bereitgestellte PPTX; Logoasset und Farben entnommen.
- Dorint: https://hotel-magdeburg.dorint.com/de/anreise-kontakt
- Arena-Adresse: https://caluma.jobs/messen-events/hotels/dorint-herrenkrug-parkhotel-magdeburg/

**Hinweis:** Dieses Dashboard ist eine vorbereitete Arbeitsversion, kein offizielles IHF-Veröffentlichungsportal.

## QR-Code

Der QR-Code verweist auf die geplante Adresse https://j9tj97f89n-ship-it.github.io/ihf-wm-2027-dashboard/ . Diese ist erst nach Veröffentlichung unter dem vorgesehenen Repository-Namen gültig. Bei abweichender Adresse den QR-Code und den Link in `index.html` aktualisieren.

## Spieltage

`cities[ORT].matchDays` enthält die Spieltage. `stage` beschreibt die Phase. Quelle: offizieller WM-Spielplan https://handball2027.com/de/wm-spielplan-modus und die dort verlinkte PDF. Für die exakte Spielansetzung stets den aktuellen Spielplan konsultieren; IHF kann Termine ändern.
