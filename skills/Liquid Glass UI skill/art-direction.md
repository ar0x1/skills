# Art Direction & Design Intelligence

Liquid Glass is a *supporting actor*. The star is the content and the composition. Think like an art director first, engineer second.

## 1. Pre-build thinking (answer in writing, briefly)

| Question | Why it matters | Example answer |
|---|---|---|
| What is the product & its job? | Sets tone & density | "Focus-timer app for deep work" |
| Who uses it, where, on what device? | Sets contrast, size, hit areas | "Designers, desktop + iPhone, often evening → dark-first" |
| What's the #1 thing on screen? | That's content: solid, large | "The running timer" |
| What are the 3 actions people take? | These become glass controls | start/pause, switch mode, open stats |
| What emotion? | Drives palette/motion | calm, precise, quietly luxurious |
| What's *behind* the glass? | Glass is only as good as its backdrop | warm gradient field with a large dark/bright contrast + generated artwork |
| What stays opaque? | Protects readability | stats tables, settings forms |
| Performance envelope? | Chooses fidelity tier | mobile web → F1/F2, desktop Chromium → F3 for hero |

If the brief is thin, *decide* — don't ask. State the assumptions in the rationale.

## 2. Direction archetypes (pick one; don't blend more than two)

| Archetype | Backdrop | Palette | Type | Radius/motion |
|---|---|---|---|---|
| **Aurora Studio** | Large soft gradient fields (OKLCH), grain 3% | Deep indigo → coral → amber, one cool counter-hue | Geometric sans display (Sora, Manrope, General Sans) | Pills; slow, silky springs |
| **Editorial Glass** | Full-bleed photography, big serif headlines | Neutral + 1 accent from photo | High-contrast serif display (Fraunces, Instrument Serif) + Inter | Mixed: capsule glass, sharp image edges; restrained motion |
| **Night Instrument** | Near-black with luminous data, subtle depth lines | Graphite + signal accent (lime/cyan) | Mono/grotesk pair (JetBrains Mono, Geist) | Smaller radii (12–20), crisp, fast springs |
| **Soft Tactile** | Warm light, paper/ceramic textures, 3D objects | Cream, clay, sage, ink | Rounded grotesk (Nunito Sans caution; prefer Figtree) | Large radii, bouncy-but-controlled |
| **Spatial Calm** (visionOS-like) | Defocused environment photo, dim | Muted blues/violets, white labels | SF-like, light-medium weight | Large radii, generous padding, slow fade |
| **Kinetic Pop** | Saturated colour fields, shapes, motion graphics | 2–3 punchy hues on near-white or black | Heavy grotesk, tight tracking | Capsules; energetic, quick springs |

Anti-default rule: *do not* produce the default purple→blue gradient with three blurred circles unless it is a conscious archetype choice with a distinctive twist (custom curve, grain, layered contrast, image).

## 3. Composition principles

- **Hierarchy via scale and weight first**, then colour, then glass. One dominant focal element per view (≥ 2× the size of the next).
- **Asymmetry with a clear axis.** Align to a 12-col grid; break it deliberately once (an oversized type, an offset image).
- **Whitespace is a material.** Section padding 96–160px desktop; glass elements get breathing room (≥ 24px to neighbours).
- **Proportion:** use ratios (1:1.618, 3:2, 4:5) for imagery; hero type ~ 8–12 words max; line lengths 45–75ch.
- **Depth by layering, not shadows alone:** background field → large content shapes/type → imagery → glass chrome. Let big type or shapes *pass under* glass to show refraction.
- **Edges & safe areas:** floating glass respects safe areas, ≥ 12–24px edge inset; never touches viewport edge (that makes it a bar, not a floating lens).
- **Rhythm:** alternate dense and airy sections; vary layout per section (no repeating "icon + title + text" card grids three times).
- **Restraint:** if a screenshot has more than ~3 glass surfaces, or glass covers more than ~30% of the viewport, remove some.

## 4. Designing the backdrop (the glass is only as good as what's under it)

Required qualities:
1. **Luminance variance** — a bright and a dark region ≥ 35% apart in lightness, so tint/shadow adaptation and refraction are visible.
2. **Structure to bend** — edges, big type, shapes, photo detail, or grid lines. Pure smooth gradients make refraction invisible; add one structural element (large headline, geometric shape, scrolling content).
3. **Colour with intention** — 1 dominant, 1 secondary, 1 spark (≤ 10% area).
4. **Texture** — 2–4% noise (SVG `feTurbulence` data-URI, `mix-blend-mode: overlay`) removes banding and makes blur feel physical.
5. **Movement (optional)** — slow (> 30s loops) transform-only motion on large shapes; or content scrolling underneath. Pause for reduced motion.

Backdrop recipes:
```css
/* Layered gradient field (OKLCH) — no blur-blob performance trap */
.field {
  background:
    radial-gradient(60% 50% at 18% 12%, oklch(78% .17 35 / .95), transparent 62%),
    radial-gradient(55% 45% at 88% 22%, oklch(62% .20 285 / .95), transparent 60%),
    radial-gradient(70% 60% at 60% 100%, oklch(45% .15 255), transparent 65%),
    oklch(22% .05 265);
}
.field::after { content:""; position: fixed; inset: 0; pointer-events: none; opacity: .05; mix-blend-mode: overlay;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='160' height='160'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>"); }
```
- Photography: choose images with a clear subject, space for type, and tonal range; apply `object-fit: cover` and a subtle `linear-gradient` darkening under dense glass, not over the whole image.
- Generated imagery: request "no text, soft depth of field, high dynamic range, space for UI".
- When backdrop is unknown/user-controlled (wallpapers, UGC), pick `regular`/`thick` tiers and rely on scrims.

## 4b. Where glass sits in the composition

Put glass on **edges of attention** — the chrome around content — and keep the focal centre free of glass. Glass elements should *relate* in shape language: one radius personality per view (capsule family **or** squircle family), plus concentric inner radii.

## 5. Typography direction

- Two families max: UI sans + optional display (serif or grotesk). Differentiate by *role*, not decoration.
- Hero: 56–120px, weight 600–700 for sans or 400–500 for serif; tracking −0.03 to −0.045em; line-height .95–1.05; `text-wrap: balance`.
- Section titles 32–48; body 16–18 (line-height 1.55); UI text 14–15 (600 on glass).
- Type *over* glass: keep ≥ 15px and ≥ 550 weight; use `--lg-label` tokens; avoid thin, grey, or tiny text.
- Large type behind glass is excellent refraction material: place outlines, bold words or numerals partially under bars/cards.
- Use true italics, tabular numbers, small caps for labels (`font-variant-caps: all-small-caps; letter-spacing: .06em`).

## 6. Iconography direction

- Consistent stroke (1.75px @ 24 grid), round joins, no mixed filled/outline except to indicate state.
- Optical sizing: 20px in controls, 24px in nav, 16px inline; align to text cap-height.
- Prefer inline SVG with `currentColor`; label every icon-only button (`aria-label`) and add tooltips.
- Avoid emoji as iconography in production UI.

## 7. Content sophistication (avoiding "AI template" feel)

- Real copy with a point of view; specific numbers, nouns, verbs. No lorem ipsum, no "Unlock the power of…".
- Every section has a *reason to exist* and a unique layout move.
- Details that signal craft: tabular numbers, consistent concentric radii, optical alignment, thoughtful empty/loading/error states, keyboard shortcuts hints (`⌘K`), subtle noise, restrained colour, state transitions that feel physical.
- Micro-copy is human and short.

## 8. Decision matrix: should this be glass?

Answer top to bottom; first "yes" decides.
1. Is it long-form/dense reading content? → **opaque**
2. Is it a data input/table/list the user scans for > 3s? → **tonal/opaque**
3. Does it float above scrolling content and provide controls/navigation? → **glass-regular**
4. Does it overlay media/artwork? → **glass-clear (+ scrim)**
5. Is it a transient surface (menu, tooltip, toast, sheet)? → **glass-regular/thick**
6. Is it the primary action? → **tinted glass** (or solid accent for max contrast)
7. Otherwise → **tonal**

## 9. Worked examples (brief → decisions)

**A. Music player landing (Editorial Glass)**
Backdrop: full-bleed album photo + warm gradient scrim at bottom. Content: giant serif title partially passing under the glass nav. Glass: nav capsule (regular optical), transport capsule (clear, artwork-adaptive tint), one tinted "Play" pill. Opaque: tracklist (solid rows), lyrics. Motion: nav thickens on scroll; play/pause morph; lens glides across the scrubber.

**B. Analytics dashboard (Night Instrument)**
Backdrop: graphite with a faint isometric grid & one luminous accent glow *in the data*, not the background. Solid: KPI tiles, charts. Glass: floating segmented time-range control, filter pills, chart inspector (thick). One tinted CTA "Export". Motion: segmented lens slide, inspector spring-follow. No glass sidebars — use a solid rail with a glass active indicator.

**C. Mobile fitness app (Soft Tactile)**
Backdrop: warm gradient field with a large 3D ring graphic; content scrolls under a glass tab bar (regular, selection lens) and glass nav title that collapses. Solid: workout cards, history lists. Glass: bottom sheet at peek (clear) → thick at full, FAB (tinted) expands into three actions. Haptic-like pressed micro-states.

**D. SaaS marketing (Aurora Studio)**
Backdrop: OKLCH aurora field + noise + oversized product screenshot (solid, with real UI). Glass: floating nav pill, a "live" feature toggle cluster demonstrating real controls refracting the screenshot behind them, one tinted CTA. Sections alternate layout: asymmetrical hero, pinned scroll story, bento of **solid** tiles with a single glass hover inspector, pricing in solid cards with a glass billing toggle.
