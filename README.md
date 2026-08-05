# Diwan (ديوان)

**Diwan** — in Arabic, historically the administrative bureau where official
records and reports were collected, organized, and kept — is a self-hosted
editor for building and maintaining recurring HTML reports and presentations.

No AI. No black-box conversion. What you import is what you get back out.

---

## What it does

- **Import HTML exactly as-is** — pixel-perfect, in an iframe, not
  reconstructed. Your fonts, layout, and structure stay untouched.
- **Edit anything from a dashboard panel** — click any text, table, chart, or
  image and edit it from the sidebar, not by fighting with raw HTML.
- **Real Excel import** — upload `.xlsx`/`.csv`, get an editable table plus a
  chart automatically linked to it. Edit a cell, the chart redraws.
- **PDF import** — each page becomes its own slide, rendered pixel-perfect.
- **A saved report library** — duplicate last week's report instead of
  rebuilding from scratch every time.
- **Present mode** — a clean, full-screen view for showing the report,
  whether it's a slide deck or a real scrolling page.
- **Section-aware editing** — works with fixed-size slide decks *and* long
  scrolling reports (auto-detects `<section>` elements, handles collapsed
  accordion regions so nothing is unreachable).
- **Zero backend** — everything runs client-side. Reports live in memory for
  the session; export whenever you want to keep one.

## What it deliberately doesn't do

- **No AI.** Nothing is generated, rewritten, or "improved" automatically.
  Every edit is something you explicitly did.
- **No PPTX import.** There's no way to render PowerPoint pixel-perfectly in
  a browser. Export your deck to PDF first (File → Export → Create PDF in
  PowerPoint), then import that — it'll look identical, because it's a real
  render of PowerPoint's own output.
- **No automatic chart-from-table recalculation for bespoke/aggregated
  charts.** If a chart is driven by a separate, pre-computed dataset (sums,
  percentages, groupings) rather than raw rows, Diwan won't guess your
  aggregation logic — you edit the chart directly instead. Charts you build
  or import *inside* Diwan (table + linked chart) do update automatically.

## Tech stack

- React + Vite
- [lucide-react](https://lucide.dev) for icons
- [SheetJS (xlsx)](https://sheetjs.com) for Excel parsing
- [pdf.js](https://mozilla.github.io/pdf.js/) (loaded on demand) for PDF import
- No backend, no database — static site

## Getting started

```bash
npm install
npm run dev
```

Open the local URL it prints (usually `http://localhost:5173`).

Build for production:

```bash
npm run build
npm run preview   # sanity-check the production build locally
```

## Deploying

1. Push this repo to GitHub.
2. On [vercel.com](https://vercel.com), **Add New → Project**, select the repo.
3. Leave the defaults (Vite is auto-detected — build command `vite build`,
   output directory `dist`).
4. Deploy. Every push to `main` redeploys automatically.

## Persistence

Reports currently live in memory for the browser session — refreshing the
page resets the library. This is a deliberate MVP simplification, not a bug.
The natural next step, in order of effort:

1. `localStorage` — persists on one browser/device, no backend needed.
2. IndexedDB — same idea, handles larger data (e.g. big Excel imports) better.
3. A real backend (Supabase, Vercel Postgres, Firebase, etc.) — needed only
   if you want reports to follow you across devices or to share access with
   someone else.

## Project structure

```
src/
  App.jsx        — the entire application (editor, library, present mode)
  main.jsx       — React entry point
  backgrounds.js — built-in background image options
index.html
package.json
vite.config.js
```

## Known limitations

- Single-user, no auth, no multi-device sync (see Persistence above).
- No visual thumbnails are generated for imported files beyond a live
  scaled-down iframe preview.
- Undo/redo granularity is per-edit, not per-keystroke.

## License

Add whichever license fits how you plan to use/share this
(MIT is a common permissive default if you're unsure).
