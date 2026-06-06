# stekel — a curated library

A clean, Apple-grade recreation of the content of **stekel.org**: a learning
library of **~270 books**, 38 museums, 22 languages, timelines and founding
documents, organized by the Dewey Decimal system.

The full catalog was built from stekel.org's live sitemap (388 pages), with each
book's author, cover art and Dewey class resolved from Open Library at build time.

**Every page's full text is mirrored.** Click any book, museum, language,
document, timeline era or interview and its complete original content — citations,
summaries, quotes, phrase guides, transcripts — opens in a reader (353 pages
mirrored verbatim from stekel.org).

## Open it

It's a static site — no build step, no server required.

```
open index.html
```

Or double-click `index.html` in Finder. For the smoothest experience (and to
avoid any `file://` quirks), you can serve it:

```
python3 -m http.server 8000   # then visit http://localhost:8000
```

## The site (this is the whole deliverable)

| File | What it is |
|------|------------|
| `index.html` | Page structure |
| `styles.css` | Design system — warm paper palette, serif display + system sans, dark mode |
| `app.js` | Renders the content and wires search, filtering, scroll reveals, scrollspy |
| `data.js` | Catalog metadata — titles, authors, classes, covers, descriptions |
| `content.js` | Full mirrored page text for every item (≈9.5 MB, 353 pages) |

## How it's organized

It's a **multi-page site** driven by a tiny client-side router (no framework, no
build). The home page is a compact hub; the catalog and every single item open as
their own page (`#/item/<slug>`), scrolled to the top, with breadcrumbs and
previous/next navigation. Sections (Timelines, Languages, Documents, Study,
Voices) are their own pages too. The browser back button and shareable URLs all
work.

## Features

- **Real cover art** — books show their actual covers (Open Library); museums and
  guides get tasteful icon covers
- **On-demand descriptions** — open any book and its real description streams in
  live from Open Library (with a curated cache for the marquee titles)
- **A drifting cover wall** — the real covers stream past beneath the hero
- **Everything opens as its own page** — books (cover, description/full text,
  Dewey class, prev/next within the class), museums, languages, documents,
  timeline eras and interviews — each a real, linkable page scrolled to the top
- **⌘K command palette** — search titles & authors *and the full text of all 353
  pages*; arrow-key navigation, highlighted snippets, jump anywhere instantly
- **Shareable deep links** — opening an item updates the URL (`#/slug`); the
  browser back button closes it
- **Recently viewed** — the home hub remembers the last items you opened
- **"More in this shelf"** — every detail page suggests related items from its class
- **★ Favorites** — star any item; your shelf lives at `#/saved` (saved in-browser)
- **Keyboard ← / →** flips between items within a class on a detail page
- **Surprise me** — jump to a random book
- **Theme toggle** — light / dark / system, remembered across visits
- **Reading time** shown on every mirrored page
- **Searchable catalog** — full-text across titles, authors and sections
- **Filter by kind** (books / museums / guides) and **drill into any Dewey class**
- **Dark mode** — automatic, follows your system
- **Responsive** — desktop, tablet, mobile with a slide-in menu
- **Motion with taste** — scroll reveals, progress bar, active-section nav,
  all disabled under `prefers-reduced-motion`

## Adding / editing content

All content lives in `data.js`. To add an item, drop an entry into the right
Dewey class's `items` array:

```js
{ t: "Title", a: "Author", k: "book" }   // k: "book" | "museum" | "guide"
```

To give it cover art / a cached description, add to the `COVERS` / `KEYS` /
`DESCRIPTIONS` maps at the bottom of `data.js` (keyed by title).

Since the catalog was auto-classified, a handful of long-tail titles may sit in a
neighbouring Dewey class — just move the entry to the class you prefer.

## Dev tooling (optional, not part of the site)

The `*.mjs` scripts (build/resolve/screenshot), `*.json` build outputs,
`package.json` and `node_modules/` are development-only. The site itself is just
`index.html`, `styles.css`, `app.js`, `data.js`. The dev files can be deleted
without affecting it.
