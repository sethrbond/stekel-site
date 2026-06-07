# stekel-site — Claude Code context

## What this is
Apple-grade static recreation of stekel.org — Eric Bond's Dewey Decimal learning library.
~270 books, 38 museums, 22 languages, timelines, founding documents, 353 mirrored pages.

## Architecture (read this before touching anything)

**No framework. No build step. Pure vanilla JS + CSS, served as static files.**
- `index.html` → shell + script tags (data.js → content.js → app.js, in that order)
- `app.js` is wrapped in an **IIFE** `(function(){ "use strict"; ... })()`
- `data.js` / `content.js` declare globals with `var` (not `const`) so they're visible inside app.js's IIFE via `window`. If you ever add a new top-level variable to data.js that app.js needs to read, it MUST be `var`, not `const`. `const` at script scope does NOT attach to `window` and will be invisible to the IIFE — this caused a multi-hour debug session.

**File roles:**
| File | Role |
|---|---|
| `index.html` | Page shell + hash router mount point |
| `styles.css` | Full design system — warm paper palette, dark mode, responsive |
| `app.js` | IIFE: router, ⌘K search, cover rendering, gallery injection, AI synthesis client |
| `data.js` | DEWEY catalog, COVERS map (with `local:` fields pointing at assets/stekel/), PAGE_IMAGES map (slug → [image filenames]) |
| `content.js` | Mirrored HTML for 353 stekel.org pages, with inline `<figure class="pg-fig-inline">` blocks injected at correct heading positions |
| `sw.js` | Service worker — network-first, offline cache. **Bump the cache version (stekel-vN) every time you change app.js, styles.css, or data.js or users get stale files.** |
| `server.mjs` | Node static server + POST /api/overview (AI synthesis via Anthropic API). Reads ANTHROPIC_API_KEY from .env |
| `assets/stekel/` | 3,418 real images from stekel.org (covers, maps, diagrams, portraits, museum photos). 1.4GB. NOT in git. |
| `.env` | `ANTHROPIC_API_KEY=...` — never commit |

## Running locally
```bash
npm install
echo "ANTHROPIC_API_KEY=sk-ant-..." > .env
STEKEL_PORT=8765 node server.mjs
# open http://localhost:8765
```

## Key patterns in app.js

### Cover rendering
```js
function coverSrc(cov, size) {
  if (cov && cov.local) return "assets/stekel/" + cov.local;  // Eric's real photo
  if (cov && cov.c) return `https://covers.openlibrary.org/b/id/${cov.c}-${size}.jpg`; // fallback
  return "";
}
```
`COVERS` in data.js has entries like `"1493": { c: 12345, local: "1493_by_Mann.jpg" }`.
The `local` field was added to 182 of 196 entries. The others only have `c` (Open Library ID) and fall back gracefully.

### Gallery injection
Images from Eric's site are in two places:
1. **Inline** (`content.js`): `<div class="pg-inline-gallery"><figure class="pg-fig-inline">...` injected directly after the matching section heading in the mirrored page HTML. 155 pages have this. These are the "correct position" images.
2. **Bottom gallery** (`galleryHTML()` in app.js): fallback for pages whose headings couldn't be matched. `galleryHTML` checks `if (pageContent.includes("pg-fig-inline")) return ""` to avoid duplicating images that are already inline.

`PAGE_IMAGES` in data.js maps `slug → [filename, ...]` for 180 pages. It's declared as `var PAGE_IMAGES` (must be `var` — see IIFE note above).

### Service worker discipline
Every time you change a file that the SW caches (app.js, styles.css, data.js, content.js), bump `const CACHE = "stekel-vN"` in sw.js. Otherwise users (and you during testing) get the old version. Always hard-refresh (⌘⇧R / Ctrl+Shift+R) after changes.

### AI synthesis
`server.mjs` exposes `POST /api/overview` — takes `{term, sources, fresh}`, calls Anthropic API, caches result in `./cache/`. The site gracefully falls back to a "compiled overview" when the endpoint isn't reachable (static Vercel deploy works fine without it).

## What's NOT in git (don't try to commit these)
- `assets/stekel/` — 1.4GB, gitignored. Must be present locally for images to work.
- `.env` — API key, gitignored.
- `node_modules/` — regenerate with `npm install`.
- `cache/` — AI synthesis cache, regenerates automatically.
- `_harvest/` — build-time research data (page crawls, image manifests). Not needed to run.

## Vercel deployment
The static site deploys to Vercel as-is (just connect the GitHub repo). Covers, catalog, ⌘K search, inline galleries all work. The AI synthesis needs the API key set as a Vercel env var AND `/api/overview` extracted as a serverless function — or just skip it (graceful fallback).

The `assets/stekel/` images are not in the GitHub repo. For Vercel to serve them you need one of:
- Git LFS (complex, paid)
- Upload to Cloudflare R2 / S3 and update the `assets/stekel/` base path
- Run `node server.mjs` on a separate host that has the files

## Known sharp edges
1. **IIFE scope**: `var` in data.js = visible globally. `const` = invisible to app.js. Don't change existing `var` declarations to `const` in data.js.
2. **SW cache**: bump `stekel-vN` or you'll debug a "change isn't working" that's actually a cached old file.
3. **scroll-behavior: smooth** on `html` fights per-frame `scrollLeft` animations. The ribbon has `scroll-behavior: auto` set explicitly to override it.
4. **Reduce Motion**: OS-level Reduce Motion kills CSS animations. The spinner and ribbon are intentionally kept alive under reduce-motion (they're non-vestibular); heavy reveals are correctly disabled.
5. **content.js inline figures**: the `<figure>` blocks use escaped HTML inside a JSON string. If you ever regenerate content.js, the inline figure injection needs to be re-run (`_harvest/heading_image_map.json` has the mapping).
