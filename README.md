# Spindletop: Anatomy of a Gusher

**Unit 6 · 7th Grade Texas History · Cotton, Cattle, Railroads, and the Age of Oil**

A clickable scene diagram of the Spindletop oil discovery near Beaumont,
Texas, on January 10, 1901. Tap the glowing hotspots on an illustrated hill
— above ground and an underground cutaway of the buried salt dome — to learn
what each part is and what happened there. A **before/after toggle** swaps
the quiet, waiting hill for the boomtown it becomes one year later (TEKS
7.7A, 7.1B, 7.19C). Everything a student reads is written at a 5th-grade
reading level.

This is a **Pattern B standalone app** (per the shared *Common Build
Standards*): one self-contained `index.html` with inline CSS/JS, two images
in `assets/images/`, **no server, no login, no data collected, no browser
storage**.

## The eight hotspots

| Spot | Shown in | Band |
|---|---|---|
| The Derrick | Before & After | Surface |
| The Rotary Rig | Before & After | Surface |
| Drilling Mud | Before & After | Surface |
| The Salt Dome | Before & After (always there) | Underground cutaway |
| The Gusher | After only | Surface |
| Patillo Higgins | Before only | Surface |
| Anthony Lucas | Before only | Surface |
| The Boomtown | After only | Surface |

Finding all 8 requires toggling between both states at least once — the
mechanic itself proves the "one hill, two very different moments" point.
The underground band is a hand-drawn SVG cutaway (ink-on-parchment style,
matching the house map look) rather than a generated image, since it needs
to show bent rock strata, the salt dome, and trapped oil pockets clearly —
Higgsfield fights geology diagrams with labels, so this one is Sonnet-drawn
per the spec's own fallback note.

The boomtown card is written to hold **both the boom and the bust** in one
story: land prices spiking as much as 100x, new oil companies founded here
(the seeds of Texaco and Gulf) — and so much oil flooding the market that
prices crashed to pennies a barrel. Patillo Higgins's card credits his
self-taught geological reasoning, not luck, for finding the site.

## Run it locally

It works from a plain file open — just double-click `index.html`. To
preview it the way Wix will serve it (over HTTP), from this folder run any
static server, e.g.:

```bash
npx --yes serve .        # or: python -m http.server 8080
```

Then open the printed `http://localhost:…` URL.

## Deploy (GitHub Pages → Wix)

1. Push this folder to a GitHub repo (lowercase, hyphenated name; image
   filenames are already lowercase, no spaces).
2. **Settings → Pages → Deploy from branch → `main` / root.** GitHub serves
   `index.html` at the Pages URL.
3. In Wix: **Add → Embed Code → Embed a Site**, paste the HTTPS Pages URL,
   size the frame ~1000×760. Test at phone width (the layout holds to 360 px).
4. To update: push to GitHub, then hard-refresh to clear cache.

## Accessibility & standards

- Responsive to 360 px; hotspot info always shows in the **panel below**
  the image (no hover-only), so it works on touch.
- Hotspots are real `<button>`s — keyboard-navigable, with `aria-label` /
  `aria-pressed`; the panel, progress bar, and toggle caption are
  `aria-live` regions.
- Color is never the only signal: hotspots are **numbered** and get a
  checkmark once visited; the before/after toggle pairs color with icons
  (🌾 / 🔥) and text labels; each card is tagged with when it's found.
- Body text 16px+; `prefers-reduced-motion` stops the dot pulse.

## Art

Two hero scenes generated with **Higgsfield** (`nano_banana_2`, 16:9),
following the Common Build Standards art direction and dignity rules: a
quiet hillside with a lone derrick and a small drilling crew at work, and
the same hill one year later with the gusher still blowing and a boomtown
grown up around it. No gore, no injury — the gusher's power is conveyed
through scale and distance. Compressed JPEG, ~94–152 KB each. The
underground salt-dome cutaway is a hand-drawn SVG, not a generated image.

---
*Made for 7th Grade Texas History · TEKS 7.7A, 7.1B, 7.19C · Common Build Standards, Pattern B.*
