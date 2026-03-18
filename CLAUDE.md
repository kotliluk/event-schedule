# Schedule Highlighter

Static web page that shows a karate competition schedule and highlights categories for a selected competitor.

## How it works

1. `data.js` contains two constants:
   - `COMPETITORS` — object mapping competitor names to arrays of category strings
   - `SCHEDULE` — array of rows, each with `time` (string) and `tatami` (array of 7 cells, null for empty)
2. `index.html` — self-contained page that renders the schedule table, search bar, and highlighting logic
3. Category matching uses normalization (lowercase, collapse whitespace, normalize diacritics like ó→o) to handle minor differences between PDF extractions

## Generating for a new event

To regenerate the page from new PDFs:

1. Place the new `schedule.pdf` and `list.pdf` (or CSV) in the project root
2. Use the Python extraction script below to regenerate `data.js`
3. Update the event title/date in `index.html` header section

### PDF extraction approach

```bash
pip3 install pdfplumber
```

**Schedule PDF**: Use `pdfplumber` to extract the table. The schedule is expected to be a single table with columns: Time, Tatami 1-7. Fix split cells (text broken across rows) by merging continuation fragments (lines starting with "STV)", "Kyu)", etc.) back into the cell above.

**Competitor list PDF**: Extract text line by line with regex:

```
^\d+\s+(.+?)\s+((?:Kumite|Kata|Karate|Kihon|Kids|Chytání|kumite|kata).+)$
```

Group by name → array of categories.

If the list is CSV instead of PDF, parse it directly — the goal is `{name: [category1, category2, ...]}`.

### Key considerations

- The PDF structure may vary between events. Check the extracted data for:
  - Split cells (text broken across PDF rows) — merge them
  - Ceremony/break rows — handle as a special merged row
  - Inconsistent spacing in category names (e.g., "(9. kyu)" vs "(9.kyu)") — the normalize function handles this
- The competitor list format may also vary (PDF, CSV, different column layouts). Adjust the extraction regex accordingly.
- Category names must match between the competitor list and the schedule after normalization. Verify with a few test competitors.

## Deployment

This is a static site (just `index.html` + `data.js`). Deploy to GitHub Pages by pushing to a `gh-pages` branch or configuring Pages to serve from the `main` branch root.

## File structure

```
index.html     — main page (HTML + CSS + JS)
data.js        — extracted data (COMPETITORS + SCHEDULE)
schedule.pdf   — source schedule (not needed at runtime)
list.pdf       — source competitor list (not needed at runtime)
```
