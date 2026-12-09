# Motion & Interaction

Motion in Liquid Glass communicates **material**: glass has mass, surface tension and light. Animation is never decorative; each motion answers one of: *what changed? where did it come from? what can I do?*

## 1. Principles

1. **Continuity** — shared-element/FLIP; the same surface moves, it doesn't swap.
2. **Springs, not tweens** for position/size/scale. Easing curves for opacity/colour.
3. **Short and responsive** — direct manipulation responds in the *same frame* (0ms); transitions 180–420ms; large sheet/morph max 560ms.
4. **Interruptible** — every animation can be reversed mid-flight without jumping (springs/CSS transitions; avoid keyframe sequences for state).
5. **Proportional** — larger surfaces move slower and with more damping. A 20px knob 260ms; a full sheet 480ms.
6. **Light moves with matter** — when a surface moves/presses, its specular and glow shift too.
7. **Quiet by default** — idle UI is still. No ambient looping on glass except purposeful loading.

## 2. Timing & spring tokens

| Use | Duration | Curve |
|---|---|---|
| Hover/focus colour & rim | 120–180ms | `linear` / `ease-out` |
| Press down | 100–140ms | `--lg-ease-soft` |
| Press release / knob / lens slide | 380–480ms | spring (`linear()` overshoot 3–8%) |
| Popover/menu | 220–280ms | `--lg-ease-emph` |
| Dialog / sheet | 360–520ms | `--lg-ease-emph` |
| Page-level shared element | 420–560ms | `--lg-ease-emph` |

JS spring (framer-motion / motion) defaults: `{ type: 'spring', stiffness: 420, damping: 34, mass: .9 }` (snappy control) · `{ stiffness: 260, damping: 28 }` (panels) · `{ stiffness: 180, damping: 24 }` (large). Damping ratio ≈ 0.75–0.95. >1.0 overshoot ratio = cartoon.

CSS spring: use `linear()` (token `--lg-ease-spring`); generate with the desired stiffness/damping. Provide `ease-out` fallback via `@supports not (transition-timing-function: linear(0, 1))`.

## 3. Interactive states (pressed, hover, focus)

```css
.glass-control { transition: transform 140ms var(--lg-ease-soft), box-shadow 200ms var(--lg-ease-soft), filter 200ms; }
.glass-control:hover:not(:disabled) { /* brighter rim + subtle lift */ --lg-rim-hi-a: 1; transform: translateY(-1px); }
.glass-control:active:not(:disabled) { transform: scale(.96); box-shadow: var(--lg-shadow-1);
   transition-duration: 90ms; }
.glass-control:focus-visible { outline: none; box-shadow: var(--focus-ring), var(--lg-shadow-2); }
```
- **Pressed glass becomes slightly more transparent and lights up** (the interior glow layer opacity → 1, tint alpha −20%), as if a finger pushes it closer to the content.
- Touch: no hover styles under `@media (hover: none)`. Pressed state must show within 1 frame (`touch-action: manipulation`).
- Focus: ring is always visible for keyboard (`:focus-visible`); never `outline: none` without replacement. Ring colour = accent; on tinted accent glass use white ring + dark gap.

## 4. Fluid transitions — morph & FLIP

**Morph a surface (button → menu):** keep **one** element, animate `width/height/border-radius/position`. Content fades with offset: outgoing 0→80ms, incoming 120→260ms.

```tsx
// motion (framer-motion) layout morph — same element, new size
<motion.div layout layoutId="search" transition={{ type:'spring', stiffness:380, damping:34 }}
            style={{ borderRadius: open ? 24 : 999 }} className="lg">
  <motion.div layout="position">{open ? <SearchField/> : <SearchIcon/>}</motion.div>
</motion.div>
```
Notes: set `borderRadius` via `style` (not class) so motion corrects distortion; wrap content in `layout="position"` to avoid text stretching.

**Without a library — FLIP:**
```ts
function flip(el: HTMLElement, mutate: () => void, opts: KeyframeAnimationOptions = { duration: 420, easing: 'cubic-bezier(.32,.72,0,1)' }) {
  const first = el.getBoundingClientRect(); mutate(); const last = el.getBoundingClientRect();
  const dx = first.left - last.left, dy = first.top - last.top, sx = first.width / last.width, sy = first.height / last.height;
  el.animate([{ transformOrigin: 'top left', transform: `translate(${dx}px,${dy}px) scale(${sx},${sy})` },
              { transformOrigin: 'top left', transform: 'none' }], opts);
}
```
**View Transitions API** for route/state morphs: `document.startViewTransition(() => update())` with `view-transition-name` on the shared glass; style `::view-transition-group(nav) { animation-duration: 450ms; animation-timing-function: var(--lg-ease-emph); }`. Always feature-detect.

## 5. Merge / split (the "liquid" gooey behaviour)

Neighbouring glass controls that belong together visually *fuse*. When one detaches (e.g. a FAB splitting into actions) show a metaball bridge:

```html
<svg width="0" height="0"><filter id="goo"><feGaussianBlur in="SourceGraphic" stdDeviation="8" result="b"/>
  <feColorMatrix in="b" mode="matrix" values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 22 -9" result="g"/>
  <feComposite in="SourceGraphic" in2="g" operator="atop"/></filter></svg>
```
Apply `filter:url(#goo)` to a **shape-only layer** (the tinted fills, behind the content), *never* to text/icons, and only **during** the split/merge animation (≤ 500ms) — remove after to keep text crisp and the GPU free. Backdrop-filter does not combine with gooey; use `tinted` fills for gooey demonstrations and apply real glass on the merged result.

## 6. Scroll-responsive materials

Glass bars should *react* to content scrolling beneath them.

```css
/* Scroll-driven (Chromium/Safari TP) — progressive enhancement */
@supports (animation-timeline: scroll()) {
  .nav { animation: nav-thicken linear both; animation-timeline: scroll(root); animation-range: 0 160px; }
  @keyframes nav-thicken {
    from { --lg-tint-a: .06; --lg-blur: 6px;  transform: translateY(0) scale(1); }
    to   { --lg-tint-a: .30; --lg-blur: 20px; transform: translateY(-2px) scale(.985); }
  }
}
@property --lg-tint-a { syntax: '<number>'; inherits: true; initial-value: .22; }
@property --lg-blur   { syntax: '<length>'; inherits: true; initial-value: 18px; }
```
JS fallback: `IntersectionObserver` sentinel at top → toggle `data-scrolled`; CSS transitions on tokens (transition the registered properties). Don't animate blur continuously on the main thread per scroll event; step between two states with a 220ms transition.

Other scroll behaviours:
- **Collapse on scroll down / reveal on scroll up** for tab bars (translateY + scale .92, 300ms emph). Always reveal at top and at end of content.
- **Title morph:** large title → centred small title inside nav capsule; tied to scroll progress with `animation-timeline: scroll()`.
- **Edge effect:** content passing under a bar gets a soft gradient scrim (24px) only if the content is text-dense.
- **Hide chrome** during immersive reading/video after idle; any pointer move restores in 180ms.

## 7. Contextual expansion & contraction

- Floating buttons expand to show labels when there is room/intent, contract when scrolling or space is limited.
- Toolbars dynamically **swap their action set** for selection mode by morphing width; the leading control stays anchored.
- Bottom sheets: three detents (peek 25% clear glass → half 55% regular → full thick). Material thickens with detent; handle is a 36×5px pill `--lg-label-3`. Rubber-band beyond limits (damp factor .35). Velocity-based snapping.
- Lists inside sheets scroll only when at full detent.

## 8. Micro-interactions (high-value only)

| Micro-interaction | Spec |
|---|---|
| Press squash | scale .96, 90ms in / 380ms spring out |
| Interior glow | radial gradient at pointer, opacity 0→1 140ms |
| Toggle knob stretch | width +8–10px while pressed |
| Selection lens glide | spring slide + width morph; slight overshoot 4% |
| Menu item glide | highlight pill follows hover with 160ms emph |
| Success morph | button label → ✓ (scale/rotate 220ms), then back after 1.2s |
| Loading | 16px arc spinner (1s linear), or a lens that shimmers *once* across (700ms) — never infinite shimmer on glass |
| Haptic equivalent | 1–2px translate + shadow reduction on press; `navigator.vibrate(8)` only for coarse pointer where meaningful |
| Number change | tabular-nums with vertical roll (200ms), not cross-fade |

Maximum **one** attention-grabbing motion per view at a time.

## 9. Reduced motion & accessibility

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: .001ms !important; animation-iteration-count: 1 !important; scroll-behavior: auto !important; }
  .lg, .lg-press { transition: opacity 120ms linear, background-color 120ms linear; transform: none !important; }
  .tabbar__lens, .sw__knob { transition: none; }
}
```
- Replace morphs with cross-fades ≤ 120ms; keep the *state* change clear (colour, position) without travel.
- Never rely on motion alone to convey state (also change text, icon, `aria-*`).
- No flashing > 3/sec; no parallax of glass over large areas for vestibular safety; parallax ≤ 12px if used.

## 10. Performance of motion

- Animate **transform & opacity** only. Width/height/radius animation is OK for small elements (< 400px) and one at a time; for large ones use FLIP/scale tricks or `layout` animations.
- Never animate `backdrop-filter` values on large areas; swap between 2 states with opacity-crossfaded layers if essential.
- `will-change` only during the animation; remove after `transitionend`.
- Use `pointermove` + `requestAnimationFrame`; write CSS variables, not React state, for pointer-driven effects.
- Prefer `animation-timeline` or `IntersectionObserver` to scroll listeners; passive listeners always.
