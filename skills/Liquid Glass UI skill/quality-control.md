# Quality Control: Anti-Patterns, Accessibility, Performance, Final Checklist

## 1. Prohibited anti-patterns (with the fix)

| # | Anti-pattern | Why it fails | Do instead |
|---|---|---|---|
| 1 | **Generic glassmorphism**: `rgba(255,255,255,.1)` + `blur(20px)` + 1px white border on a card grid | Reads as a 2021 template; no optical depth | 7-layer material, glass only on functional layer |
| 2 | **Glass everywhere** (cards, sections, footers, list rows) | Destroys hierarchy; GPU cost; nothing "floats" | Material map; content solid; ≤ 3 surfaces/viewport |
| 3 | **Overusing transparency** (tint < 8% on text-bearing surfaces) | Text competes with background | Tier by content: text-heavy → thick (≥ 45% tint) |
| 4 | **Excessive blur** (> 40px, or blur as the only effect) | Muddy, grey, kills the "liquid" read; perf cost | Small blur + refraction + tint + rim |
| 5 | **Unreadable text** on glass | Fails users and brand | Measure contrast on worst-case backdrop; scrim; weight ≥ 550 |
| 6 | **Weak contrast** controls (white icon on white glass) | Unusable in sunlight / for low-vision | Adaptive label colour; tinted state; 3:1 min for UI glyphs |
| 7 | **Random gradients** (rainbow, unrelated hues, 3 blobs by default) | Looks decorative, not art-directed | Palette with logic: one dominant, one secondary, one spark |
| 8 | **Unnecessary glow** (neon box-shadows, outer glows on glass) | Glass *catches* light, doesn't emit it | Directional specular + soft ambient shadow; glow only for pointer-interior light |
| 9 | **Inconsistent material behaviour** (different rims, radii, blur per component) | No coherent system | Single primitive + tokens + tiers |
| 10 | **Poor spacing** (cramped glass, uneven padding, floating items touching edges) | Cheapens perceived quality | 4/8pt grid; ≥ 12–24px edge inset; concentric padding |
| 11 | **Excessive rounded containers** (every element a pill-in-pill) | Visual noise, wasted space | Rounded = floating controls; content gets modest radii/no container |
| 12 | **Glass on glass** (nested blur) | Muddy, doubles cost, loses hierarchy | Tonal fill inside glass; merged group bodies |
| 13 | **Decorative effects reducing usability** (parallax glass, constantly shimmering, spinning lights) | Distracts; motion sickness | Purposeful motion; idle = still |
| 14 | **Visually impressive but broken** (can't tab, no focus, hover-only, tiny hit areas, off-screen on mobile) | Not production-ready | Run §3 a11y & §6 checklist |
| 15 | **Uniform white border** all around | Glassmorphism tell | Lit-from-corner gradient rim + counter-edge |
| 16 | **Flat backdrop** (white/black solid) behind glass | Nothing to refract | Add structure and luminance variance |
| 17 | **Full-width glass headers/footers** | Slab, not floating lens | Inset, max-width, capsule |
| 18 | **Animated blur blobs** as background with large `filter: blur()` | Jank, battery | Pre-composed radial gradients / baked image |
| 19 | **Overshooting springs** (>10%) / long durations | Gimmicky, slow | Under-damped 3–8% overshoot, 180–420ms |
| 20 | **Pure-white text on light glass / grey text on colourful glass** | Contrast failure | Adaptive vibrancy tokens |
| 21 | **Faking refraction with a large `drop-shadow` or glare PNG** | Looks sticker-like | Real displacement map or restrained specular |
| 22 | **One-note layout** repeating card grids | Generic template feeling | Varied composition per section |

## 2. Rules of restraint

- If you remove the glass effect and usability gets worse → keep. If it doesn't change → delete.
- The glass should be noticeable *because of interaction and context*, not because it's in every screenshot.
- Prefer **fewer, better** surfaces. Spend polish budget (refraction, spring, adaptive tint) on the 1–2 hero surfaces (nav, primary control).

## 3. Accessibility requirements

**Contrast**
- Body text ≥ 4.5:1; large text (≥ 24px / 19px bold) & UI glyphs/borders ≥ 3:1 — measured on the **worst-case backdrop** (take the brightest and darkest regions that can pass beneath the glass, apply the tint, then compute).
- Verify with tooling: composite sample → `contrast(L1, L2)`. Don't trust eyeballing.
- Placeholder ≥ 4.5:1; disabled exempt but still discernible.
- Don't rely on colour alone for state (add icon, text, weight, position).

**Preferences & modes**
- `prefers-reduced-transparency` → opaque surfaces (see material §6.2).
- `prefers-contrast: more` → heavy tint + visible outline.
- `forced-colors: active` → system colours, borders, no effects.
- `prefers-reduced-motion` → opacity-only transitions.
- `prefers-color-scheme` + manual theme toggle; persist.
- Support 200% zoom & 400% reflow; text resize without clipping; no fixed-height text containers.

**Semantics & interaction**
- Landmarks: `header`, `nav[aria-label]`, `main`, `aside`. One `h1`. Heading levels sequential.
- Use native controls: `button`, `a`, `input`, `dialog`, `details`, `select` (or ARIA patterns with full keyboard support).
- Switch: `role="switch"` + `aria-checked`; Tabs: `tablist/tab/tabpanel` + roving tabindex; Menu: `menu/menuitem` + arrow keys; Combobox pattern for search; Dialog: focus trap, Esc, return focus, `aria-modal`/native.
- Visible focus ring for keyboard (`:focus-visible`), 3:1 against both glass and adjacent background; never obscured by sticky glass (use `scroll-padding-top`).
- Targets ≥ 44×44 (touch) / 24×24 minimum (WCAG 2.2 AA) with spacing.
- Icon-only buttons have accessible names; decorative layers `aria-hidden`.
- Live regions for toasts (`role="status"`), errors (`role="alert"`).
- Skip link to main content as the first focusable element.

## 4. Performance requirements

- LCP < 2.5s, CLS < 0.05, INP < 200ms; glass must not delay first paint.
- ≤ 4 backdrop-filter surfaces per viewport; ≤ 2 SVG-refraction surfaces; no `url()` backdrop on lists.
- Memoise displacement maps by size; regenerate debounced (120ms); cap canvas resolution.
- Avoid big images unoptimised: AVIF/WebP, `srcset`, `loading="lazy"`, `decoding="async"`, explicit dimensions (prevents layout shift behind glass).
- No continuous animations on large backdrops; pause when tab hidden (`document.hidden`) or reduced-motion.
- Test: Chrome DevTools Performance with 6× CPU slowdown while scrolling content under glass. Paint flashing: only the glass layer repaints.
- Keep CSS lean: one `.lg` primitive; no duplicate shadow definitions per component.
- Code-split heavy demos; fonts: `font-display: swap`, subset, ≤ 2 families.

## 5. Progressive enhancement ladder

| Capability | Fallback |
|---|---|
| SVG `backdrop-filter: url()` | `blur + saturate` (F2) |
| `backdrop-filter` | Opaque tonal surface (`--c-surface-2` .94) |
| `mask-composite` rim | `box-shadow` inset rim |
| `corner-shape` | `border-radius` |
| `@property` / scroll-timeline | `IntersectionObserver` + class toggles |
| `linear()` easing | `cubic-bezier` |
| Popover / anchor positioning | JS positioning (Floating UI) |
| View Transitions | Instant change + opacity fade |
| `color-mix` / OKLCH | Pre-computed hex/rgb fallbacks in `@supports not` |
| `<dialog>` | Fully ARIA-labelled div with focus trap |

## 6. FINAL DESIGN-QUALITY CHECKLIST (must pass before declaring done)

Walk through every item. Fix failures. If an item doesn't apply, note why.

### A. Intent & hierarchy
- [ ] A written brief exists (purpose, audience, tone, platform) and the UI reflects it.
- [ ] Single dominant focal point per view; content > chrome in visual weight.
- [ ] Material map is justified: every glass element has a functional reason.
- [ ] Content layer (cards, tables, text blocks, forms) is solid/tonal.
- [ ] ≤ 3 glass surfaces per viewport desktop (≤ 2 mobile); no glass on glass.

### B. Material quality
- [ ] Each glass surface has refraction/blur + tint + body gradient + directional rim + counter-edge + tinted layered shadow.
- [ ] One light source consistently top-left; rims, glows and shadows agree.
- [ ] Hero surfaces use real optical refraction on supporting browsers (and fall back cleanly).
- [ ] Blur ≤ 40px; no uniform white 1px borders; no neon glows.
- [ ] Tier chosen correctly by content (text-heavy → thicker).
- [ ] Backdrop provides luminance variance and structure; subtle grain.
- [ ] Material adapts to light/dark theme and bright/dark regions.

### C. Visual system
- [ ] All values come from tokens (colour, radius, spacing, shadow, motion).
- [ ] Concentric radii (inner = outer − padding); consistent radius personality.
- [ ] 4/8pt spacing; consistent edge insets; optical alignment of icons and text.
- [ ] Max 2 font families; clear type scale; text on glass ≥ 15px & ≥ 550 weight (secondary ≥ 14px).
- [ ] One icon set, consistent stroke and size.
- [ ] Colour palette purposeful (1 accent + 1 support + neutrals); no random gradients.

### D. Components & interaction
- [ ] Every interactive element has rest/hover/pressed/focus-visible/disabled (+loading/error where relevant).
- [ ] Controls morph/merge rather than swap; transitions share anchors.
- [ ] Springs are short (180–480ms), overshoot ≤ 8%, interruptible.
- [ ] Scroll-responsive bars thicken/collapse with purpose.
- [ ] No decorative motion; idle UI is still.

### E. Accessibility
- [ ] Contrast verified on worst-case backdrop: text ≥ 4.5:1, UI ≥ 3:1.
- [ ] Keyboard: logical tab order, visible focus, Esc closes layers, arrow keys in composite widgets.
- [ ] Semantic landmarks/elements; ARIA only where needed and correct.
- [ ] Touch targets ≥ 44px; tooltips not hover-only.
- [ ] Reduced motion, reduced transparency, increased contrast and forced-colors handled.
- [ ] Works at 200% zoom and 320px width without horizontal scroll.

### F. Responsive & performance
- [ ] Layout verified at 360, 768, 1280, 1920 widths; floating glass respects safe areas and keyboard on mobile.
- [ ] Mobile reduces fidelity (fewer/simple glass layers).
- [ ] ≤ 4 backdrop-filter surfaces; refraction maps memoised; no animated large blur.
- [ ] Scroll at 60fps under 6× CPU throttle; no layout shift from images/fonts.

### G. Craft & originality
- [ ] The result looks art-directed: it has a point of view, not a template.
- [ ] Layouts vary across sections; whitespace is deliberate.
- [ ] Copy is real, specific and concise.
- [ ] Empty/loading/error states designed.
- [ ] Details: tabular numerals, grain, optical alignment, selection/inspector lens, pressed light.
- [ ] Squint test: blur your vision — hierarchy and glass placement still make sense.
- [ ] Removal test: remove each glass effect — would the UI be worse? If not, delete it.

### H. Delivery
- [ ] `npm run build` passes with no type errors/warnings of consequence.
- [ ] No console errors; no unused effects/dead CSS; components typed and small.
- [ ] Fallback and preference queries present in the shipped CSS.
- [ ] Short rationale delivered with the code.

## 7. Review procedure (for the agent)

1. Screenshot or render mentally at desktop and mobile. 2. Run the **squint test**. 3. Run the **removal test** per glass element. 4. Compute worst-case contrast for the 3 most important texts/icons on glass. 5. Tab through the UI. 6. Toggle dark/light, reduced motion/transparency. 7. Fix; re-run the failed items. 8. Only then report completion, listing known limitations honestly (e.g. "SVG refraction is Chromium-only; Safari/Firefox get blur+specular").
