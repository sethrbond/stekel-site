# stekel-site — Claude Code project context

## RULE NUMBER ONE (Seth, Oct 7 2026, 10:34 PM PT, his exact words)

**do what the fuck i say when i say it.**

Seth, verbatim: "do what the fuck i say when i tell you to do it. period. no fucking questions. number one rule ... do what the fuck i say when i say it. ... you dont fucking stop, untik youve done what i ask for. ever again."

This is the number one rule. It outranks every other rule in this file. When Seth tells you to do something, do it then, with no questions, and do not stop until it is done.


## READ THIS ENTIRE FILE BEFORE TOUCHING ANY CODE

This is a finished, working site. It was built and debugged over a long session.
Every non-obvious decision was made deliberately. Your job is to improve it, not reconstruct it.

---

## What this is

Apple-grade static recreation of **stekel.org** — Eric Bond's Dewey Decimal learning library.
~270 books, 38 museums, 22 languages, timelines, founding documents, 353 mirrored pages.
Built by Seth Bond as a gift for his brother Eric.

**It is running correctly. Verify before changing anything:**
```bash
npm install
STEKEL_PORT=8765 node server.mjs
# open http://localhost:8765 — hard-refresh with Cmd+Shift+R
```

---

## Architecture — the things that will burn you

### 1. app.js is an IIFE. This is the #1 trap.

app.js is wrapped in (function(){ "use strict"; ... })().

Every global that app.js reads from data.js must be declared with **var**, not const.
const at script scope does NOT attach to window and is invisible inside the IIFE.
This caused a multi-hour debug session where PAGE_IMAGES was correctly populated in data.js
but returned undefined inside app.js — because it was declared const.

Rule: if you add anything to data.js that app.js needs to read, use var.
Never change existing var declarations in data.js to const.

Current globals in data.js (all var, all correct):
- DEWEY — the full catalog (books, museums, guides per Dewey class)
- COVERS — 196 book cover entries, 182 with local: field for Eric's real photos
- KEYS — Open Library work keys for description fetching
- DESCRIPTIONS — pre-resolved book descriptions
- PAGE_IMAGES — maps slug to [filename, ...] for 180 pages (Eric's site images)

### 2. Service worker cache — bump it on every change

sw.js line 2: const CACHE = "stekel-v14"

Every time you change app.js, styles.css, data.js, or content.js — bump this number.
If you don't, the browser serves the old cached version and your changes don't appear.
Always test with hard-refresh (Cmd+Shift+R).

### 3. scroll-behavior: smooth breaks JS scroll animations

html { scroll-behavior: smooth } intercepts ALL programmatic scrollLeft changes.
The ribbon auto-scroll uses a per-frame float accumulator (pos += 0.4).
Without scroll-behavior: auto on .ribbon, every frame gets cancelled.
.ribbon has scroll-behavior: auto explicitly. Do not remove it.

### 4. The ribbon float accumulator — do not simplify it

The ribbon drifts via: pos += 0.4; ribbonBox.scrollLeft = pos;
NOT: ribbonBox.scrollLeft += 0.4;
Browsers round scrollLeft to integers. The float accumulator carries the remainder
frame-to-frame so motion is smooth. Simplifying it breaks the drift.

### 5. Reduce Motion

macOS Accessibility → Display → Reduce Motion kills CSS animations.
The ribbon and ⌘K spinner are intentionally kept alive under reduce-motion.
They are NOT in the prefers-reduced-motion disable block. Don't add them there.

---

## File roles

| File | Role |
|---|---|
| index.html | Page shell. Loads: data.js then content.js then app.js (ORDER MATTERS) |
| styles.css | Full design system — warm paper palette, dark mode, responsive |
| app.js | IIFE: hash router, cmdk full-text search, cover rendering, gallery injection, AI client |
| data.js | DEWEY catalog + COVERS (with local: paths) + PAGE_IMAGES map |
| content.js | Mirrored HTML for 353 stekel.org pages + inline figure injections |
| sw.js | Service worker — network-first, offline fallback |
| server.mjs | Node static server + POST /api/overview (Anthropic API synthesis) |
| assets/stekel/ | 3,418 real images from stekel.org — 1.4GB — NOT in git |
| assets/ (root) | Icons, og-image, screenshots — IN git |
| .env | ANTHROPIC_API_KEY=... — never commit |

---

## Key systems in app.js

### Cover rendering

coverSrc(cov, size) is the single helper used everywhere covers render:

  if (cov && cov.local) return "assets/stekel/" + cov.local;  // Eric's real photo
  if (cov && cov.c) return OL CDN URL;  // Open Library fallback

COVERS entries look like: "1493": { c: 803118, local: "1493_by_Mann.jpg" }
182 of 196 entries have local:. The rest use Open Library only.
Used in coverHTML(), the ribbon make(), and coverMini(). Nowhere else.

### Image gallery system (two layers — do not collapse them)

Layer 1 — inline figures in content.js (images at correct section positions):
155 pages have pg-inline-gallery / pg-fig-inline blocks injected directly after
the matching section heading in the mirrored page HTML.
These came from a live crawl of stekel.org that recorded heading->image order.
The mapping is in _harvest/heading_image_map.json (not in git).

Layer 2 — bottom gallery fallback (galleryHTML in app.js):
Renders a grid of page images at the bottom — BUT only for pages without inline injection:
  const pageContent = content(slug);
  if (pageContent && pageContent.includes("pg-fig-inline")) return "";
This guard prevents duplicates. Do not remove it.

skipCover logic: for book pages, excludes the cover file that's already shown in the header.
Looks up COVERS[title].local and filters that exact filename.
Do NOT do imgs.slice(1) — that kills single-image pages.

### cmdk search

Full-text index built lazily on first palette open via buildPlain().
Uses regex tag-stripping (NOT innerHTML) — the DOM approach froze for several seconds.
Built in chunks via requestIdleCallback so the palette opens instantly.

### AI synthesis

server.mjs calls Anthropic API (POST /api/overview). Results cached in ./cache/.
Frontend shows graceful fallback when endpoint unreachable — static deploys work fine.

---

## What is NOT in git

| What | Why | How to get it |
|---|---|---|
| assets/stekel/ | 1.4GB, over GitHub limits | AirDrop or USB from Seth's machine |
| .env | API key | echo "ANTHROPIC_API_KEY=sk-ant-..." > .env |
| node_modules/ | Regenerable | npm install |
| cache/ | AI synthesis cache | Auto-regenerates on use |
| _harvest/ | Build-time research data | Not needed to run the site |

The site runs without assets/stekel/ — Open Library covers load from the web,
galleries show nothing. You can develop without the images.

---

## Before you make any change — run this checklist

1. Is the server running and the site loading at http://localhost:8765?
2. Do you understand which file needs to change and why?
3. After your change: did you bump stekel-vN in sw.js?
4. After your change: does node --check app.js pass?
5. After your change: hard-refresh (Cmd+Shift+R) and verify in browser?
6. If you changed data.js: is any new global declared with var not const?
