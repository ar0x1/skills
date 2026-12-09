---
name: liquid-glass-ui
description: Design and build elite Liquid Glass interfaces (Apple-style optical, refractive, adaptive glass) for web and app frontends. Use when the user asks for Liquid Glass, glass UI, translucent/refractive navigation, floating toolbars, tab bars, glass controls, "iOS 26 / visionOS feel", or a premium next-generation interface. Teaches material physics, art direction, tokens, components, motion, accessibility, fallbacks, and quality control. NOT for generic glassmorphism cards.
---

# Liquid Glass UI — Elite Design & Implementation Skill

> Liquid Glass is a **material**, not a filter. It is a thin, optically active layer that
> *floats above content*, bends the light passing through it, catches highlights on its edge,
> and reshapes itself when touched. Your job is to design the **content** so the glass has
> something worth bending, and to spend glass **only where it earns its place**.

## 0. How to use this skill (progressive disclosure)

Read this file fully first. Then load only the references you need:

| Need | File |
|---|---|
| Design thinking, direction archetypes, backgrounds, typography, composition | `references/art-direction.md` |
| Tokens (CSS variables, light/dark, radii, spacing, type, shadows) | `references/design-tokens.md` |
| Material code: layered CSS, SVG refraction, specular, React `<Glass>`, fallbacks | `references/material-implementation.md` |
| All 16 components with purpose, rules and code | `references/components.md` |
| Springs, morphing, pressed/hover/focus, scroll-responsive glass | `references/motion-interaction.md` |
| Anti-patterns, accessibility, performance, final checklist | `references/quality-control.md` |

Minimum for a small task (one component): this file + `design-tokens.md` + `material-implementation.md`.
Minimum for a full interface: all of them. **Always** finish with `quality-control.md`.

---

## 1. Liquid Glass is NOT glassmorphism

| Glassmorphism (forbidden default) | Liquid Glass (target) |
|---|---|
| `backdrop-filter: blur(20px)` + `rgba(255,255,255,.1)` + 1px white border | Layered material: refraction + adaptive tint + specular rim + inner depth + ambient shadow |
| Glass on every card, everywhere | Glass only on the **functional layer** (nav, controls, toolbars, transient surfaces) |
| Blur hides the background | Background stays *legible and alive*; edges **bend** it (lensing) |
| Static box | Surface with **mass**: it deforms, springs, morphs, merges with neighbours |
| Same look on any background | **Adapts**: tint/contrast/shadow respond to what's beneath (light ↔ dark) |
| White glow outlines | Edge highlight is **directional**, lit from a single light source, brighter at corners |
| Decorative | Purposeful: glass signals "this floats above content and is interactive" |

If your output could be mistaken for a Dribbble glassmorphism template, **start over**.

### The 8 properties every glass surface must express
1. **Dynamic translucency** — content beneath is visible and reacts as it scrolls under.
2. **Optical depth** — refraction at the bezel, layered transparency, soft internal volume.
3. **Fluid surface** — one cohesive body, continuous curvature (use squircle / large capsule radii).
4. **Specular highlights** — controlled, directional, strongest on the top-left rim, faint on the opposite.
5. **Edge definition** — a 2-part rim: bright light-catching edge + dark thin counter-edge for separation.
6. **Adaptive appearance** — tint and shadow strength change with backdrop luminance and theme.
7. **Material hierarchy** — clear / regular / thick glass + opaque for content. Never everything equal.
8. **Fluid motion** — spring physics, morphing, interactive squash & glow on press.

---

## 2. The two-layer model (the single most important structural rule)

```
┌──────────────────────────────────────────────┐
│  FUNCTIONAL LAYER  (Liquid Glass)            │  nav · tab bar · toolbar · FAB · menus
│  floats, refracts, interactive               │  sheets · tooltips · toasts · controls
├──────────────────────────────────────────────┤
│  CONTENT LAYER  (solid, rich, expressive)    │  imagery · type · data · color · cards
│  gives the glass something to bend           │
└──────────────────────────────────────────────┘
```

- **Content is never glass.** Cards, list rows, tables, articles, forms bodies are *solid or tonal* surfaces.
- **Glass never stacks on glass.** A glass element inside a glass container uses *fill/tint only*, no second blur/refraction. (Exception: grouped controls that **merge** into one body — see §8.)
- **Glass needs rich content under it.** Flat white/black background = glass has nothing to show. Provide gradients with luminance variation, imagery, large type, color fields, or moving content. See `art-direction.md §4`.

### Where glass adds genuine value (use)
Floating nav/tab bars · toolbars · segmented controls · FABs · popovers/menus · bottom sheets (partial) ·
media transport controls over artwork · tooltips · toasts · search pills · sliders/toggle knobs · contextual action clusters.

### Where it does NOT (keep solid/opaque)
Body copy containers · data tables · forms with long input lists · settings rows · code blocks · charts' plot areas ·
full-page backgrounds · anything the user must read for more than ~3 seconds on a busy backdrop · primary CTAs that need maximum conversion contrast (use a *tinted* or solid button instead).

> **Rule of three:** at most ~3 distinct glass elements visible per viewport on desktop, ~2 on mobile
> (a toolbar/nav, one control cluster, one transient surface). More requires explicit justification.

---

## 3. Design workflow (do this in order, every time)

### Step 1 — Brief
Write 5 lines before any code: **purpose · audience · primary task · emotional tone · platform/viewport**.
Infer sensibly; never ask for confirmation on small gaps.

### Step 2 — Content hierarchy
List the 3 levels: (1) the one thing the user came for, (2) supporting actions, (3) chrome. Level 1 is
content (solid, large, expressive). Level 3 is glass. Level 2 is tonal/tinted.

### Step 3 — Material map
Make a table: *element → material → reason.* Materials: `opaque`, `tonal`, `glass-clear`, `glass-regular`, `glass-thick`, `glass-tinted`.
If you cannot state a reason, the element is not glass.

### Step 4 — Art direction
Pick one direction (see `art-direction.md §2`) and commit: palette, background strategy, type pairing,
radius personality, motion personality. Originality > safety. Avoid the default purple-blue blob wallpaper.

### Step 5 — Build tokens first
Declare CSS variables (`design-tokens.md`) before components. No magic numbers in components.

### Step 6 — Build the material, then components
Implement `.lg` / `<Glass>` once (`material-implementation.md`). Every component composes it.

### Step 7 — Motion & states
Every interactive glass element ships with: rest · hover · pressed · focus-visible · disabled (+ loading if relevant).

### Step 8 — Adapt & degrade
Test on light/dark backdrops, mobile width, `prefers-reduced-motion`, `prefers-reduced-transparency`,
`prefers-contrast: more`, `forced-colors`, and a browser with no `backdrop-filter` refraction.

### Step 9 — Quality gate
Run the checklist in `quality-control.md`. Fix, don't excuse.

---

## 4. Anatomy of a glass surface (the 7-layer stack)

Build every glass element from these layers, bottom → top. Skipping layers is how glassmorphism happens.

| # | Layer | Technique | Purpose |
|---|---|---|---|
| 1 | **Ambient shadow** | 2–3 stacked `box-shadow`s, low alpha, tinted not black | Lifts the surface; sells "floating" |
| 2 | **Backdrop processing** | `backdrop-filter: blur(a) saturate(b) brightness(c)` (+ SVG refraction on Chromium) | Translucency + lensing |
| 3 | **Adaptive tint** | `background: color-mix()` / rgba using `--lg-tint` | Legibility + theme adaptation |
| 4 | **Body gradient** | 135° soft gradient 6–14% alpha white → 0–3% | Volume; thicker feel at one corner |
| 5 | **Specular rim** | `inset` shadows / mask-composited gradient border, lit from top-left | Edge definition |
| 6 | **Inner depth** | inset dark shadow at bottom/right + soft inner light at top | Thickness |
| 7 | **Content** | Text/icons with their own contrast guarantee | The reason the element exists |

### Minimum viable surface (memorise this)

```css
.lg {
  --lg-tint: rgb(var(--lg-tint-rgb) / var(--lg-tint-a));  /* compose on the element, never on :root */
  position: relative;
  isolation: isolate;
  border-radius: var(--lg-r, 28px);
  background:
    linear-gradient(135deg, rgb(255 255 255 / .14), rgb(255 255 255 / .02) 55%),
    var(--lg-tint);
  -webkit-backdrop-filter: blur(var(--lg-blur)) saturate(var(--lg-sat)) brightness(var(--lg-bright));
          backdrop-filter: blur(var(--lg-blur)) saturate(var(--lg-sat)) brightness(var(--lg-bright));
  box-shadow:
    inset 0 1px 0 0 rgb(255 255 255 / .55),            /* top specular */
    inset 1px 0 0 0 rgb(255 255 255 / .25),            /* left specular */
    inset 0 -1px 0 0 rgb(0 0 0 / .10),                 /* counter-edge */
    inset 0 0 18px 0 rgb(255 255 255 / .10),           /* inner glow */
    0 1px 2px rgb(0 0 0 / .08),
    0 8px 24px -4px rgb(var(--lg-shadow-rgb) / .22),
    0 24px 48px -12px rgb(var(--lg-shadow-rgb) / .18);
}
```
Upgrade path: add gradient-mask rim (`material-implementation.md §3`), SVG refraction (`§4`), pointer-tracked specular (`§5`).

---

## 5. Material tiers

| Tier | Blur | Tint alpha | Use | Legibility |
|---|---|---|---|---|
| `clear` | 2–6px (+refraction) | 4–8% | Over media/artwork; media controls | Needs dimming layer under it **or** only icons with text-shadow |
| `regular` (default) | 14–22px | 14–28% | Nav, toolbars, tab bars, menus | Good on mixed backdrops |
| `thick` | 28–40px | 40–62% | Sheets, dialogs, sidebars with text | Strong; text-safe |
| `tinted` | 14–22px | 22–40% of *accent* | Primary action, active state, selected tab | Text uses accent-contrast color |
| `opaque` | none | 100% | Content surfaces, tables, forms, fallbacks | Maximum |

Choose by **what is on top** (text-heavy → thicker) and **what is below** (busy → thicker).
Blur is the *last* lever, not the first: refraction + tint + highlight carry the material; blur is just legibility support. Keep `blur ≤ 40px`.

---

## 6. Adaptive appearance (required)

Glass must respond to context. Implement at least:

1. **Theme adaptation** — tokens swap on `prefers-color-scheme` / `[data-theme]` (`design-tokens.md §2`).
2. **Backdrop-luminance adaptation** — over bright regions use a darker tint + stronger shadow; over dark regions a lighter tint + brighter rim. Implement via:
   - `data-backdrop="light|dark|media"` set per region (design-time, simplest, preferred), or
   - runtime sampling for hero media (`material-implementation.md §7`), or
   - scroll-driven: tint opacity increases as content scrolls under the bar (`motion-interaction.md §6`).
3. **Accent adaptation** — glass over colorful content picks up that color via `saturate()` (1.4–1.8) and a subtle `color-mix` of the accent into tint — never a random gradient.
4. **Contrast guarantee** — text on glass must hit WCAG AA (4.5:1 body, 3:1 large/UI) **against the worst-case backdrop**, tested with the tint alone. Add a scrim (`--lg-scrim`) when needed.

---

## 7. Shape language

- Controls & bars: **capsule** (`border-radius: 999px`) — pure continuous curvature is the signature.
- Containers: **concentric radii**. `inner = outer − padding`. A 32px card with 8px padding holds 24px children. Never mismatched corners.
- Prefer `corner-shape: squircle` (progressive enhancement) with a plain `border-radius` fallback.
- Radius scale: `8 · 12 · 16 · 20 · 28 · 36 · 999`. Max one "big" radius per view region; avoid wrapping every element in a rounded container (excess rounding is an anti-pattern).
- Glass elements sit on a **4/8pt grid**; floating elements keep ≥ 12px (mobile) / 16–24px (desktop) from viewport edges.

---

## 8. Fluid behavior (what makes it "liquid")

Liquid Glass elements behave like a single drop of material:

- **Morph**: a button becomes a menu; a tab-bar pill slides between tabs, stretching in transit; a search icon expands into a field. Animate **size, radius and position of the same surface** — don't cross-fade two separate boxes.
- **Merge**: adjacent glass controls in one cluster share a single body (one blur, one rim) with subtle separators — and can *pinch apart* via a gooey SVG filter when splitting (`motion-interaction.md §5`).
- **Squash & stretch**: on press, scale to ~0.96 with a springy return; add an interior glow following the pointer.
- **Lift**: on hover, increase specular and shadow slightly; do not translate more than 1–2px.
- **Continuity**: a transition's start and end share a visual anchor (shared element, FLIP). No pops.

Motion is **springy and short**: 180–420ms, critically-damped to slightly under-damped. Never bouncy cartoon overshoot (>8%).

---

## 9. Typography & iconography (glass is only as good as what's printed on it)

- UI font: system stack with SF/Inter feel: `"SF Pro Display", "SF Pro Text", Inter, system-ui, ...`. Display type for hero content: pair with a distinctive face (see `art-direction.md §5`).
- On glass: weight **500–650**, never ≤ 400 below 15px. Tracking `-0.01em` for ≥ 20px, `0` below. Use `font-feature-settings: "tnum"` for numbers.
- Text on glass gets **vibrancy**: `color: rgb(var(--lg-label))` (≈ 92% opacity primary, 62% secondary, 38% tertiary). Never pure #fff at 100% on light glass; never pure grey on colorful glass.
- Optional subtle `text-shadow: 0 1px 2px rgb(0 0 0 / .18)` for `clear` glass over media.
- Icons: **SF-Symbols-like**, 1.5–2px stroke, rounded caps/joins, 20px in controls (24px in nav), optically centered, `currentColor`. One icon family only.

---

## 10. Non-negotiables (hard rules)

1. Glass = functional layer only. Content is solid/tonal.
2. Every glass surface uses ≥ 5 of the 7 layers; refraction/specular are mandatory on hero-level surfaces.
3. Never stack backdrop-filters (glass in glass) except merged groups.
4. Text contrast ≥ AA on worst-case backdrop; scrim if needed.
5. A solid, tested fallback exists for no-`backdrop-filter`, `prefers-reduced-transparency`, `forced-colors`.
6. Every interactive element has hover, pressed, **focus-visible**, disabled states and ≥ 44×44px hit area on touch.
7. Respect `prefers-reduced-motion`: replace springs/morphs with ≤ 120ms opacity changes.
8. Backdrop-filtered elements ≤ ~4 per viewport; no animating `blur()` radius or large `backdrop-filter` surfaces on every frame.
9. Semantic HTML first (`nav`, `button`, `dialog`, `role="tablist"`…). Effects are decoration layered on a working structure.
10. Design tokens only — no hard-coded colors, radii, or shadows in components.
11. One light source (top-left, ~-35° from vertical) across the whole interface.
12. Art direction is committed: a deliberate palette, background, type pairing and motion personality — not defaults.

---

## 11. Output contract for the coding agent

When asked to build a Liquid Glass interface, deliver:

1. A short **design rationale** (brief, material map, direction) — max ~15 lines, in your message or as a code comment/README.
2. **Tokens file** (`tokens.css`) + **material primitive** (`Glass` component or `.lg` classes).
3. **Components** composed from the primitive.
4. **A rich content layer** (imagery/gradients/type) so the glass visibly interacts — never glass over blank white.
5. **Fallbacks + accessibility** wired in (not "left as an exercise").
6. A passing **build** and a self-review against `quality-control.md §6`.

Write clean, typed, componentised code; no dead effects; comment *why* for non-obvious material values.

---

## 12. Quick reference — the Liquid Glass mantra

> **Content is solid. Chrome is glass. Glass bends, it doesn't just blur.**
> **One light source. Two-part rim. Three tiers of thickness. Few surfaces. Springy motion.**
> **If the glass doesn't improve usability or focus, delete it.**
