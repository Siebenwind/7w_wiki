# Styling-Profil & Portabilität

`docs/assets/custom.css` ist der einzige in `mkdocs.yml` geladene Einstiegspunkt. Er importiert die beiden Schichten in fester Reihenfolge und enthaelt anschliessend die komponentenspezifischen Regeln der Archivoberflaeche:

1. `docs/assets/themes/base.css`
   - Portabler Kern (Farbtokens, Typografie, Tabellen, Banner)
   - Ohne Abhängigkeit von `.md-*` Klassen
2. `docs/assets/themes/material.css`
   - Optionales Profil für MkDocs Material / GitHub Pages
   - Enthält nur `md-*`-spezifische Overrides

3. `docs/assets/custom.css`
   - Kanonischer Bundle-Einstieg fuer MkDocs
   - Startseite, Aktivitaetskarten und mobile Korrekturen

## Umschalten auf anderes Wiki-Layout

In `mkdocs.yml` bleibt nur `assets/custom.css` eingetragen. Fuer ein anderes Wiki-Layout werden dessen Imports angepasst; so kann keine der drei aktiven CSS-Schichten versehentlich aus der publizierten Seite fallen.

Asset-Regel:
- `docs/assets/` ist die Live-Asset-Surface fuer publizierte Artefakte und production-only.
- `System/Design_Assets/` ist historischer bzw. quellseitiger Design-Bestand.

## Designrichtung

**Nachtarchiv** (gewaehlt im Dezember 2026): Kerzenlicht, Gold und Schiefer.

- Standard ist die dunkle Darstellung (`slate`): Grund `#121419`, Flaechen `#1a1d23`, Text `#ede3cf`, Gold `#d4a84b`. Die helle Darstellung (`default`) ist der Lesesaal bei Tag mit dunklem Gold `#7a5a1e`.
- Kopfzeile, Reiter und Suchleiste bleiben in beiden Darstellungen nachtdunkel.
- Schriften: Cinzel fuer Titel und Navigation, Crimson Pro fuer Lesetext. Beide liegen selbst gehostet unter `docs/assets/fonts/` (SIL Open Font License), es werden keine externen Schriftdienste geladen.
- Startseite: Inselkarte als abgedunkelter Hero, Siegel, ein Zitat aus den Quellen und die zehn Kammern als Bildkacheln (`docs/assets/nachtarchiv/`).
- Texte der Welt tragen das Design: Zitate werden woertlich aus den Quellen uebernommen.

## Mobile Mindestregeln

- Die Startseite zeigt bei 390 × 844 Pixeln Suche und mindestens einen konkreten Themeneinstieg ohne Scrollen.
- Textkarten werden auf schmalen Ansichten einspaltig, die Bildkacheln der Kammern zweispaltig.
- Tabellen und Mermaid-Diagramme bleiben im Inhaltsbereich und erhalten bei Bedarf einen horizontalen Scrollbereich.
- Primaere Bedienelemente bieten mindestens 44 Pixel Beruehrungshoehe.

Gemeinsame Farbtokens stehen ausschließlich in `base.css`, jeweils getrennt für helle und dunkle Darstellung. `material.css` passt Inhaltsflächen und Tabellen an. `custom.css` begrenzt Regeln auf Leserkomponenten. Globale Positions-, Überschriften- und Ebenenregeln dürfen Suchvorschläge oder Navigation nicht verändern.

Die Abnahme erfolgt über `./7w_wiki.py test --suite reader-browser`, ergänzt durch manuelle Tastatur-, Kontrast- und Geräteprüfung. Ein CSS-Mustercheck ersetzt keine Darstellungskontrolle.
