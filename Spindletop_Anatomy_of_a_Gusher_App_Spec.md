# "Spindletop: Anatomy of a Gusher" — App Specification
### Unit 6 Interactive App · *Common Build Standards apply (Pattern B — Standalone Widget)*

## 1. At a Glance
| **TEKS** | 7.7A, 7.1B (1901), 7.19C (technology) | **Type** | Clickable scene diagram — single HTML, Pages, Wix |
|---|---|---|---|
| **Interaction** | One big illustrated scene of January 10, 1901 with ~8 hotspots — above ground and a cutaway below ground; click each for its story; a **"before/after"** toggle swaps the quiet hill for the boomtown one year later |

## 2. Content Inventory (hotspots)
**The derrick** — wooden tower holding the drilling gear. **The rotary rig** — the new way: a spinning bit that could chew through the tricky ground (cable tools kept failing here). **Drilling mud** — Spindletop's other invention: heavy mud pumped down the hole to control pressure; drillers everywhere still use the idea. **The salt dome (cutaway)** — a buried salt plug that traps oil around its flanks; why Higgins bet on this hill. **The gusher** — ~100,000 barrels a day, 100+ feet high, nine days to cap; heard and seen for miles. **Patillo Higgins** — the self-taught believer laughed at for a decade; right all along. **Anthony Lucas** — the engineer who drilled it. **The boomtown (after-view)** — Beaumont multiplies overnight; land ×100; new companies (the seeds of Texaco and Gulf); and the glut that crashed prices to pennies — boom *and* bust in one hill.

## 3. Build Notes
Data: `{hotspots:[{x, y, name, text, view:'before'|'after'|'both'}]}`. The below-ground cutaway is the app's signature — geology made visible. Higgsfield: two hero scenes (quiet grassy hill with lone derrick / same framing erupting + boomtown skyline) + a salt-dome cutaway diagram (Sonnet can draw this in SVG if generation fights the labels-free rule). Fable copy → Sonnet build → Pages → Wix. Tour here, then live it in Wildcatter.
