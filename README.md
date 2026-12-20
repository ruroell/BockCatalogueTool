# BockCatalogueTool

Lokales Single-File-HTML-Tool zum Bearbeiten von **Book-Catalogue-Backups** (`.bcbk` / `.tar`: `books.csv` + Cover-Bilder) — z. B. für die Android-App [eleybourn/Book-Catalogue](https://github.com/eleybourn/Book-Catalogue) bzw. den Import auf book-catalogue.com.

## Benutzung

- **Direkt im Browser öffnen:** [BookCatalogueTool.html](https://raw.githubusercontent.com/ruroell/BockCatalogueTool/main/BookCatalogueTool.html) (Rechtsklick → „Speichern unter") oder Datei aus diesem Repo herunterladen (`Code` → `Download ZIP`) und lokal öffnen
- **Live-Version (GitHub Pages):** https://ruroell.github.io/BockCatalogueTool/BookCatalogueTool.html
- **English version:** [BookCatalogueTool.en.html](https://raw.githubusercontent.com/ruroell/BockCatalogueTool/main/BookCatalogueTool.en.html) (UI in English; German original is the master branch file)
- Backup (`.bcbk`) per Drag & Drop oder Klick laden → Bücher bearbeiten → „Archiv herunterladen" exportiert ein kompatibles `.bcbk`

Alles läuft **lokal im Browser** — die Datei wird nicht hochgeladen. Ausnahme: Metadaten-Abfragen (Google Books, DNB SRU, lobid, Open Library) und — falls kein lokaler `vendor/`-Ordner existiert — CDN-Fallback für die Bibliotheken.

## Funktionen

- Tabelle mit Suche, Serien-/Regal-Filtern, Pagination, Sortierung (Standard / Neueste zuerst)
- Inline-Editing, Details-Dialog, Massenbearbeitung (Bücherregal/Autor/Serie mit Bandnummern)
- Serien- und Regal-Autovervollständigung; Serien-Stepper ◀ ▶ neben dem Filter
- Bücher per ISBN hinzufügen (Einzeln mit Vorschau/Quellenangabe oder Batch mit Review-Queue und „Alle hinzufügen")
- Metadaten-Quellen: Google Books, DNB SRU, lobid, Open Library (bei ISBN `978-3…` haben DNB/lobid Priorität)
- Cover: Upload/Drag&Drop/Online-Suche, echte JPEG-Konvertierung, `<uuid>.jpg`
- App-kompatibler Export: `book_uuid` (32 Hex, ohne Bindestriche), fortlaufende `_id`, Defaults (`Default`-Regal mit ID, `rating/read/anthology/signed=0`), `date_added`/`last_update_date`, Datums-/Preis-Normalisierung, Newlines als literales `\n`

## Vollständig offline

Bibliotheken lokal nach `vendor/` legen (CDN-Fallback greift automatisch, wenn sie fehlen):

- `vendor/tailwind-play.js` ← https://cdn.tailwindcss.com
- `vendor/papaparse.min.js` ← https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.4.1/papaparse.min.js
- `vendor/untar.js` ← https://cdn.jsdelivr.net/npm/js-untar@1.0.2/build/dist/untar.js

## Lizenz

 siehe [LICENSE](LICENSE)
