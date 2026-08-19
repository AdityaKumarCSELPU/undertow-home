# Undertow — Home Page

Single self-contained file: `index.html` (no build step, no dependencies beyond
Google Fonts loaded via CDN link tags).

## Deploy it yourself (any of these take under 2 minutes)

**Netlify (drag-and-drop):**
1. Go to https://app.netlify.com/drop
2. Drag `index.html` (rename the folder if needed — Netlify wants an `index.html` at the root)
3. You get a live URL immediately.

**GitHub Pages:**
1. Create a new repo, add `index.html` at the root.
2. Repo Settings → Pages → Deploy from branch → `main` / root.
3. Live at `https://<username>.github.io/<repo>/`.

**Vercel:**
1. `npx vercel` from this folder, or drag the folder into vercel.com/new.
2. No config needed — it's a static file.

## What's in the file
- Full light/dark theme pair ("Surface" / "Undertow"), toggled via a `data-theme`
  attribute and persisted in `localStorage`.
- Animated SVG "current line" behind the hero (respects `prefers-reduced-motion`).
- A mock live extraction-log panel (`setInterval`-driven, clearly illustrative — see
  DECISIONS.md for why this is a mock and not real telemetry).
- A genuinely sequential 4-step pipeline section (Detect → Rotate → Pace → Recover).
- Konami code easter egg (↑ ↑ ↓ ↓ ← → ← → b a) — reverses the current animation and
  drops a toast.
- Responsive from 390px to 1440px+, no horizontal scroll at either end.
