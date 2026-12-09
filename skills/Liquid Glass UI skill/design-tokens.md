# Design Tokens

All tokens are CSS custom properties on `:root`, swapped on `[data-theme="dark"]` / `prefers-color-scheme`.
RGB triplets (space-separated, no `rgb()`) are used so alpha can be composed: `rgb(var(--lg-label) / .6)`.

## 1. Light source & global constants

```css
:root {
  --lg-light-angle: -35deg;       /* single light source: top-left */
  --lg-ease-spring: linear(0, .009, .035 2.1%, .141, .281 6.7%, .723 12.9%, .938 16.7%, 1.017, 1.077, 1.121, 1.149 24.3%, 1.159, 1.163, 1.161, 1.154 29.9%, 1.129 32.8%, 1.051 39.6%, 1.017 43.1%, .991, .977 51%, .974 53.8%, .975 57.1%, .997 69.8%, 1.003 76.9%, 1);
  --lg-ease-soft: cubic-bezier(.22, 1, .36, 1);        /* expo-out-ish, for most UI */
  --lg-ease-emph: cubic-bezier(.32, .72, 0, 1);         /* sheet / morph */
  --lg-dur-1: 120ms;  --lg-dur-2: 220ms;  --lg-dur-3: 380ms;  --lg-dur-4: 560ms;
}
```
(The `linear()` spring has ~16% overshoot at peak and is for **scale-up of large things**; use `--lg-ease-soft` by default.
For subtle spring use a gentler curve generated at easing.dev / `linear-easing-generator`, target overshoot 3–8%.)

## 2. Color & material tokens

### Light theme
```css
:root, [data-theme="light"] {
  color-scheme: light;

  /* Content layer */
  --c-bg:            244 245 248;
  --c-surface:       255 255 255;   /* opaque content cards */
  --c-surface-2:     240 242 246;
  --c-line:          15 23 42;      /* use at .08 – .14 */

  /* Labels on glass (vibrancy) */
  --lg-label:        12 18 32;      /* alpha .92 primary */
  --lg-label-2:      12 18 32;      /* alpha .62 */
  --lg-label-3:      12 18 32;      /* alpha .38 */

  /* Accent (choose ONE per product; this is an example) */
  --accent:          0 122 255;
  --accent-contrast: 255 255 255;

  /* Glass tint base colour. The alpha comes from the tier. */
  --lg-tint-rgb:     255 255 255;
  /* ⚠ Do NOT compose `--lg-tint` here on :root. var() is resolved where the property is
     declared, so tier overrides of --lg-tint-a on descendants would be ignored.
     Compose it on `.lg` itself (see below). */

  /* Rim & shadow */
  --lg-rim-hi:       255 255 255;   /* specular colour */
  --lg-rim-hi-a:     .85;
  --lg-rim-lo:       10 20 40;      /* counter-edge colour */
  --lg-rim-lo-a:     .10;
  --lg-shadow-rgb:   20 30 60;      /* tinted shadow, never #000 */

  /* Scrim to rescue contrast */
  --lg-scrim:        rgb(255 255 255 / .35);
}
```

### Dark theme
```css
[data-theme="dark"] {
  color-scheme: dark;
  --c-bg:            8 10 16;
  --c-surface:       20 23 32;
  --c-surface-2:     28 32 44;
  --c-line:          255 255 255;   /* .08 – .14 */

  --lg-label:        255 255 255;   /* primary .94 / .66 / .40 */
  --lg-label-2:      255 255 255;
  --lg-label-3:      255 255 255;

  --accent:          10 132 255;
  --accent-contrast: 255 255 255;

  --lg-tint-rgb:     28 32 48;
  --lg-rim-hi:       255 255 255;
  --lg-rim-hi-a:     .5;            /* less intense: dark glass glints, doesn't glow */
  --lg-rim-lo:       0 0 0;
  --lg-rim-lo-a:     .45;
  --lg-shadow-rgb:   0 0 0;
  --lg-scrim:        rgb(0 0 0 / .30);
}
@media (prefers-color-scheme: dark) { :root:not([data-theme]) { /* duplicate dark tokens */ } }
```

### Tier tokens (set via utility classes / `data-tier`)
```css
/* Defaults (= regular). Declared FIRST so the tier selectors below win on equal specificity. */
.lg {
  --lg-blur: 18px; --lg-sat: 1.6; --lg-bright: 1.06; --lg-tint-a: .22;
  --lg-tint: rgb(var(--lg-tint-rgb) / var(--lg-tint-a));   /* composed on the element → tiers & states can override alpha */
}
[data-tier="clear"]   { --lg-blur: 4px;  --lg-sat: 1.5;  --lg-bright: 1.04; --lg-tint-a: .06; }
[data-tier="regular"] { --lg-blur: 18px; --lg-sat: 1.6;  --lg-bright: 1.06; --lg-tint-a: .22; }
[data-tier="thick"]   { --lg-blur: 34px; --lg-sat: 1.7;  --lg-bright: 1.04; --lg-tint-a: .52; }
[data-tier="tinted"]  { --lg-blur: 18px; --lg-sat: 1.8;  --lg-bright: 1.08; --lg-tint-a: .58;
                        --lg-tint-rgb: var(--accent); --lg-label: var(--accent-contrast); }
/* Rule: override tint with --lg-tint-rgb / --lg-tint-a, never by assigning --lg-tint. */
```
Dark theme: reduce `--lg-bright` to 0.96–1.0 (brightening dark glass looks milky/grey).

### Palette construction rules
- **Semantic colors** (success `52 199 89`, warning `255 159 10`, danger `255 69 58`, info = accent) appear as *tint on glass* at 40–60% or as solid dots/icons — never as large saturated glass slabs.
- Build palettes in OKLCH: constant chroma ramps, lightness steps of ~0.08. Prefer `color-mix(in oklab, ...)` for tints.
- Backgrounds (content layer) need **luminance variance** (a bright and a dark region ≥ 35% L apart) so the refraction is visible.
- Max: 1 accent + 1 supporting hue + neutrals. The rest is imagery.

## 3. Transparency scale (reference)

| Token | Alpha | Purpose |
|---|---|---|
| `--a-whisper` | .04–.06 | Clear glass fill |
| `--a-light` | .12–.18 | Body gradient highlights |
| `--a-regular` | .20–.28 | Regular tint |
| `--a-heavy` | .45–.62 | Thick tint |
| `--a-rim-hi` | .5–.9 | Top specular line |
| `--a-rim-lo` | .08–.45 | Counter-edge (theme dependent) |

## 4. Blur / saturation / distortion scale

| Token | Value | Notes |
|---|---|---|
| `--blur-0` | 2–4px | Clear glass, with refraction doing the work |
| `--blur-1` | 12–18px | Regular |
| `--blur-2` | 28–40px | Thick. **Hard cap 40px** |
| `--sat` | 1.4–1.9 | Colour boost; keeps glass vivid, avoids grey-wash |
| `--refract-scale` | 24–64 (px, displacement map) | 24 = subtle, 48 = hero lens, >72 = distorting/gimmicky |
| `--bezel` | 8–24px | Width of the lensing zone at the rim |

## 5. Shadow system (ambient lighting)

Shadows are *tinted* by `--lg-shadow-rgb`, three-stacked: contact · ambient · distance.

```css
--lg-shadow-1: 0 1px 2px rgb(var(--lg-shadow-rgb)/.10), 0 2px 8px -2px rgb(var(--lg-shadow-rgb)/.14);                 /* small controls */
--lg-shadow-2: 0 1px 2px rgb(var(--lg-shadow-rgb)/.08), 0 8px 24px -4px rgb(var(--lg-shadow-rgb)/.22), 0 24px 48px -12px rgb(var(--lg-shadow-rgb)/.18);  /* bars, menus */
--lg-shadow-3: 0 2px 4px rgb(var(--lg-shadow-rgb)/.08), 0 16px 40px -6px rgb(var(--lg-shadow-rgb)/.30), 0 40px 80px -20px rgb(var(--lg-shadow-rgb)/.30); /* sheets, dialogs */
```
Pressed state *reduces* shadow (surface moves toward the content layer).

## 6. Radii (concentric)

```css
--r-xs: 8px; --r-sm: 12px; --r-md: 16px; --r-lg: 20px; --r-xl: 28px; --r-2xl: 36px; --r-pill: 999px;
/* child radius = parent radius − padding  (use calc) */
.card { --pad: 12px; --r: 28px; border-radius: var(--r); padding: var(--pad); }
.card > .inner { border-radius: calc(var(--r) - var(--pad)); }
```

## 7. Spacing (4pt base, 8pt rhythm)

`--s-1: 4px; --s-2: 8px; --s-3: 12px; --s-4: 16px; --s-5: 20px; --s-6: 24px; --s-8: 32px; --s-10: 40px; --s-12: 48px; --s-16: 64px; --s-24: 96px;`

- Control internal padding: `0 var(--s-4)`; capsule height 40/44/52px.
- Bar edge inset: 12px mobile / 20px desktop; bar-to-content gap ≥ 16px.
- Section rhythm 64–128px; related groups 16–24px; label-to-value 4–6px.

## 8. Typography scale

```css
--font-ui: "SF Pro Text","SF Pro Display",Inter,"Inter var",system-ui,-apple-system,"Segoe UI",sans-serif;
--font-display: /* choose distinctive, see art-direction.md §5 */ "SF Pro Display", Inter, system-ui, sans-serif;
--fs-caption: 12px/16px;   --fs-footnote: 13px/18px;  --fs-body: 15px/22px;   --fs-callout: 16px/24px;
--fs-title3: 20px/26px;    --fs-title2: 24px/30px;    --fs-title1: 32px/38px;
--fs-hero: clamp(44px, 7vw, 96px)/.98;   /* tracking -0.035em, weight 600–700 */
```
- Weights on glass: 500 (secondary), 600 (primary), 700 (titles). Avoid 300–400 on glass.
- Optical sizes: tighter tracking as size grows. `text-wrap: balance` for headlines, `pretty` for paragraphs.
- Numbers: `font-variant-numeric: tabular-nums`.

## 9. Iconography tokens

`--icon-sm: 16px; --icon-md: 20px; --icon-lg: 24px; --icon-stroke: 1.75;` Rounded caps/joins; optical alignment (nudge play icon +1px right). Active icon = filled variant or accent color, **not** a glow.

## 10. Z-index & layering

`content 0 · sticky-headers 10 · floating-bars 20 · menus/popovers 30 · sheets 40 · dialogs 50 · toasts 60 · tooltips 70`.
Each glass element creates a stacking context via `isolation: isolate` to keep rim pseudo-elements contained.

## 11. Accessibility tokens

```css
--focus-ring: 0 0 0 2px rgb(var(--c-bg)), 0 0 0 4px rgb(var(--accent));   /* 2px gap + 2px ring */
--hit-min: 44px;
```
- Contrast pairs to verify: `label on tint`, `accent-contrast on accent tint`, `placeholder on input glass` (≥ 4.5:1).
- Provide `@media (prefers-contrast: more)` tokens: tint alpha → .8+, rim-lo alpha → .4+, blur → 0.
