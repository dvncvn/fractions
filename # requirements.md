# requirements.md — click-subdivide (web generative art PoC)

## 0. intent
Build a bold, minimal, geometric, full-bleed generative art toy on the web.

Interaction is the core mechanic:
- Each click performs exactly **one** subdivision.
- Subdivisions accumulate and the composition grows in complexity over time.
- Results should feel **interesting + unpredictable**, but still cohesive and minimal.
- Must be **performant** and “instant” feeling.

This is an **initial PoC**. Expect lots of iteration after the first build.

---

## 1. non-goals (for PoC)
- No accounts, saving to cloud, galleries, social, etc.
- No heavy UI chrome, menus, or “app” feel.
- No complex physics / 3D.
- No external frameworks required unless they materially improve performance.

---

## 2. target experience
### visual
- Full bleed canvas (fills viewport).
- Bold geometry: large flat regions, sharp edges, clean lines.
- Minimal palette: ideally 2–5 colors plus background, with high contrast.
- “Graphic design poster” vibes: simple shapes, strong negative space.
- Crisp rendering on retina displays.

### interaction
- Click anywhere:
  - pick the region under the cursor
  - subdivide it once
  - re-render immediately
- Should feel like you’re “carving” the canvas into a composition.
- Over time the composition becomes dense but readable.

### unpredictability (but controlled)
- The system should have variety:
  - division direction changes (vertical/horizontal/diagonal/irregular)
  - split ratios vary
  - occasional “special” splits (rare, but noticeable)
- Also has constraints so it doesn’t devolve into noise:
  - minimum region size thresholds
  - avoid ultra-thin slivers
  - keep overall composition balanced

---

## 3. technical approach
### rendering
Pick one primary rendering path for PoC:
- **Option A (preferred): HTML Canvas 2D**
  - simple, fast, easy to ship
  - supports hit-testing with geometry math
- Option B: SVG (can get heavy with many polygons)
- Option C: WebGL (likely overkill for PoC)

Assume Canvas 2D unless there’s a compelling reason otherwise.

### data model
Represent the artwork as a set of **regions**.

Recommended: start with axis-aligned rectangles, then allow upgrades.
- Region object:
  - `id`
  - polygon OR rect bounds
  - color / fill style
  - depth / generation number
  - metadata (last split type, etc.)

Hit testing:
- Find the region under click quickly.
- For rectangles: trivial.
- For polygons: point-in-polygon test.

### subdivision algorithm
Each click:
1. identify clicked region `R`
2. if `R` is too small to split, either:
   - ignore click, or
   - pick a nearby splittable region, or
   - apply a different “micro” transform (PoC can just ignore)
3. choose a split strategy (weighted randomness, seeded)
4. compute new regions `R1..Rn`
5. replace `R` in state with its children
6. redraw

Start with 2-way splits, but allow rare 3-way splits.

Split strategies (v1):
- **Axis split**: vertical or horizontal with ratio in `[0.3, 0.7]`
- **Offset split**: axis split but with a slight “not perfectly centered” bias
- **Diagonal split (rare)**: split rect into two triangles (requires polygons)
- **Step split (rare)**: like a “stair-step” / L-shaped division (polygons)

The PoC can begin with axis splits only, but design it so new strategies can be added cleanly.

---

## 4. constraints & guardrails
- Minimum region dimension: e.g. `min(w, h) >= 24px` (tunable)
- Avoid generating regions with extreme aspect ratios:
  - e.g. `max(w/h, h/w) <= 8` unless using a special mode
- Clamp split ratios to avoid slivers.
- Keep total region count within reason (performance):
  - PoC target: handle ~2,000 regions smoothly on modern laptops
  - degrade gracefully if count exceeds cap (see performance section)

---

## 5. color system
Provide a small set of curated palettes (3–8 palettes).
- Each palette defines:
  - background color
  - list of region colors
  - optional stroke color (or no stroke)
- Color assignment rules:
  - simplest: random color per new region (but avoid adjacent same color if easy)
  - slightly better: inherit + mutate (child uses parent color sometimes)

PoC requirement:
- at least 5 palettes
- press `P` to cycle palettes
- press `R` to reset with new seed + palette

---

## 6. randomness, seeds, reproducibility
- Use a seeded PRNG so results are reproducible.
- Seed generation:
  - default: random seed at load
  - allow `?seed=...` in URL
- Display seed unobtrusively:
  - e.g. bottom-left tiny text on hover, or in console for PoC

---

## 7. controls (minimal)
Keyboard shortcuts (PoC):
- `R` = reset (new seed)
- `U` = undo last subdivision (stack-based)
- `P` = next palette
- `S` = save current image (PNG download) *(optional for PoC, but nice)*
- `H` = toggle a tiny help overlay (shortcuts + seed)

Mouse:
- click = subdivide exactly once

Mobile:
- tap = click behavior

---

## 8. performance requirements
- 60fps feel for interaction, or at minimum no visible lag on click.
- Redraw strategy:
  - simplest: full redraw each click
  - optimize if needed: redraw only changed regions (optional)
- Use `requestAnimationFrame` for render scheduling.
- Use device pixel ratio scaling for crisp lines.
- Avoid expensive per-frame work; only render on interaction.

If region count exceeds threshold (e.g. 3000):
- optionally switch to:
  - no strokes
  - simplified rendering
  - refuse to subdivide tiny regions

---

## 9. layout + resizing
- Full bleed: canvas always matches viewport.
- On resize:
  - choose one:
    - (A) preserve composition via normalized coordinates and reflow
    - (B) freeze current bitmap and scale (fast but blurry)
    - (C) reset (unacceptable)
  - PoC: do (A) if using normalized rects.

---

## 10. implementation plan (agent deliverable)
### deliverable 1: basic PoC
- Single HTML page (or minimal Vite setup).
- Full-bleed canvas.
- Start with 1 region (entire canvas).
- Click subdivides a rectangle into 2 rectangles.
- Palette system (5 palettes).
- Seeded PRNG.
- Undo / reset.

### deliverable 2: polish pass
- Better region selection rules.
- Guardrails for slivers.
- Small help overlay.
- Proper DPR scaling.
- Tuned weights for split direction and ratio.

### deliverable 3 (stretch): “special splits”
- Rare diagonal splits (introduce polygon regions).
- Rare step/L splits (polygons).
- Option to toggle special splits on/off.

---

## 11. acceptance criteria
PoC is successful if:
- Clicking rapidly feels responsive and stable.
- Each click produces a visually obvious subdivision.
- After ~50–200 clicks the composition still feels bold + readable.
- Palette cycling and reset work reliably.
- Undo works for at least the last 50 steps.
- No memory leak / runaway CPU.

---

## 12. notes for iteration
Expect to iterate on:
- split weights + ratio distributions
- min size constraints
- palette selection + color assignment logic
- special split frequency
- region choice if clicked region is unsplittable
- whether strokes exist (and thickness rules)

The code should be structured so adding new split strategies is straightforward.
