# Material Implementation

How to actually build the glass. Framework-agnostic CSS first, then SVG refraction, then React.
Build in **tiers of fidelity** and stop at the level the surface deserves:

| Fidelity | Techniques | For |
|---|---|---|
| F1 Baseline | §1 layered CSS | Small controls, secondary surfaces, mobile |
| F2 Refined | F1 + §3 mask rim + §5 pointer specular | Bars, menus, sheets |
| F3 Optical | F2 + §4 SVG refraction (Chromium) | Hero lens, nav pill, media controls, toggles' knob |

Everything must degrade gracefully to F1, then to the opaque fallback (§6).

---

## 1. Layered CSS surface (F1)

```html
<div class="lg" data-tier="regular">
  <span class="lg__content">…</span>
</div>
```

```css
.lg {
  --lg-r: 28px;
  --lg-tint: rgb(var(--lg-tint-rgb) / var(--lg-tint-a));  /* compose HERE, not on :root (var() resolves where declared) */
  position: relative;
  isolation: isolate;                    /* contain pseudo layers */
  border-radius: var(--lg-r);
  color: rgb(var(--lg-label) / .92);
  background:
    linear-gradient(135deg, rgb(255 255 255 / .16) 0%, rgb(255 255 255 / .03) 50%, rgb(255 255 255 / .0) 100%),
    var(--lg-tint);
  -webkit-backdrop-filter: blur(var(--lg-blur)) saturate(var(--lg-sat)) brightness(var(--lg-bright));
          backdrop-filter: blur(var(--lg-blur)) saturate(var(--lg-sat)) brightness(var(--lg-bright));
  box-shadow:
    inset 0 1px 0 0 rgb(var(--lg-rim-hi) / var(--lg-rim-hi-a)),     /* top specular */
    inset 1px 0 0 0 rgb(var(--lg-rim-hi) / calc(var(--lg-rim-hi-a) * .45)), /* left specular */
    inset 0 -1px 0 0 rgb(var(--lg-rim-lo) / var(--lg-rim-lo-a)),    /* bottom counter-edge */
    inset -1px 0 0 0 rgb(var(--lg-rim-lo) / calc(var(--lg-rim-lo-a) * .5)),
    inset 0 0 22px 0 rgb(255 255 255 / .08),                        /* soft inner light */
    var(--lg-shadow-2);
  transition:
    transform var(--lg-dur-3) var(--lg-ease-emph),
    box-shadow var(--lg-dur-3) var(--lg-ease-soft),
    background-color var(--lg-dur-2) linear;
}
```

Rules:
- `isolation: isolate` always. A glass element without it will blend its pseudo-layers with unrelated siblings.
- Put `overflow: hidden` on the **inner wrapper**, not on `.lg` if you need the outer shadow (shadows are clipped by overflow).
- **Never** put `backdrop-filter` on an element that has an ancestor with `filter`, `opacity < 1`, `mask`, or `will-change: filter` unless you tested it — it breaks the backdrop root in Chromium/Safari.
- Animate `transform`/`opacity` only; never animate `backdrop-filter` blur radius.

---

## 2. Tiers

Set via `data-tier` (`design-tokens.md §2`). Compose; don't hand-tune per component.
Component-level tweaks are done by overriding **tokens** (`--lg-tint-a`, `--lg-r`), not properties.

---

## 3. Specular rim via mask-composited gradient border (F2)

A uniform 1px white border is glassmorphism's tell. A real rim is **lit from one side**: bright where it faces the light, nearly invisible elsewhere, with a faint secondary bounce on the opposite corner.

```css
.lg::before {                       /* specular rim */
  content: "";
  position: absolute; inset: 0;
  border-radius: inherit;
  padding: var(--lg-rim-w, 1.25px);
  background: conic-gradient(
    from var(--lg-rim-rot, -35deg) at 50% 50%,   /* -35deg rotates the 0deg peak from top to top-left */
    rgb(255 255 255 / .95)   0deg,      /* top-left light hit */
    rgb(255 255 255 / .18)  70deg,
    rgb(255 255 255 / .04) 140deg,
    rgb(255 255 255 / .38) 200deg,      /* bounce light, bottom-right */
    rgb(255 255 255 / .06) 270deg,
    rgb(255 255 255 / .95) 360deg
  );
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
          mask-composite: exclude;
  pointer-events: none;
  z-index: -1;
  mix-blend-mode: soft-light;       /* keeps rim from looking like a plastic outline; use `normal` on dark glass */
}
@supports not (mask-composite: exclude) { .lg::before { display: none; } }  /* F1 box-shadow rim still exists */
```
Tune: rim width 1–1.5px (2px only for hero lens). Dark theme: `mix-blend-mode: normal`, alpha ×0.6.
Light-from-top-left means `conic-gradient from -35deg` places the peak at the upper-left corner; adjust `--lg-rim-rot` per element only to fake pointer light (§5).

### Inner "thickness" layer
```css
.lg::after {                       /* inner volume: bright top-left lobe, dark bottom-right lobe */
  content: ""; position: absolute; inset: 0; border-radius: inherit; pointer-events: none; z-index: -1;
  background:
    radial-gradient(120% 90% at 8% 0%,  rgb(255 255 255 / .22), transparent 45%),
    radial-gradient(100% 80% at 100% 100%, rgb(var(--lg-rim-lo) / .10), transparent 55%);
}
```
Layer order trick: with `isolation: isolate` on `.lg`, give `::before`, `::after` and `.lg__glow` **`z-index: -1`**. They paint above the element's own background/backdrop but *below* its in-flow content, so content needs no z-index and text/icons are never veiled by highlights. Wrap loose text in an element anyway.

---

## 4. SVG refraction (F3, Chromium; the "liquid" in Liquid Glass)

Real glass bends the backdrop most at its **bezel** (the curved rim) and barely at all in the flat centre. Reproduce this with an `feDisplacementMap` driven by a map you generate from the element's geometry. Apply it through `backdrop-filter: url(#id)`.

> Support: `backdrop-filter: url(#svg)` works in Chromium (Chrome/Edge/Arc/Opera). Safari and Firefox ignore it → fall back to F1. **Detect, don't sniff.**

### 4.1 Displacement map generator (pure TS, no deps)

```ts
// lib/displacement.ts
export interface MapOpts {
  width: number; height: number;
  radius: number;             // corner radius in px (use height/2 for capsule)
  bezel: number;              // lensing band width in px, ~ 8–24
  profile?: (t: number) => number; // 0 at rim → 1 at inner edge; returns refraction strength 0..1
}

// Convex-lens-like falloff: strong at the rim, easing to 0 inside.
const convex = (t: number) => Math.pow(1 - t, 2.2);

/** Signed distance from point to rounded-rect boundary (negative inside). */
function sdRoundRect(x: number, y: number, w: number, h: number, r: number) {
  const px = Math.abs(x - w / 2) - (w / 2 - r);
  const py = Math.abs(y - h / 2) - (h / 2 - r);
  const outside = Math.hypot(Math.max(px, 0), Math.max(py, 0));
  return outside + Math.min(Math.max(px, py), 0) - r;
}

export function makeDisplacementMap({ width: w, height: h, radius, bezel, profile = convex }: MapOpts): string {
  const c = document.createElement('canvas'); c.width = w; c.height = h;
  const ctx = c.getContext('2d')!;
  const img = ctx.createImageData(w, h);
  const e = 0.75;                                   // gradient epsilon
  for (let y = 0; y < h; y++) {
    for (let x = 0; x < w; x++) {
      const px = x + 0.5, py = y + 0.5;
      const sd = sdRoundRect(px, py, w, h, radius);
      const depth = -sd;                            // distance inside the rim
      let dx = 0, dy = 0;
      if (depth >= 0 && depth < bezel) {
        // outward normal = gradient of the SDF
        let nx = sdRoundRect(px + e, py, w, h, radius) - sdRoundRect(px - e, py, w, h, radius);
        let ny = sdRoundRect(px, py + e, w, h, radius) - sdRoundRect(px, py - e, w, h, radius);
        const len = Math.hypot(nx, ny) || 1; nx /= len; ny /= len;
        const m = profile(depth / bezel);
        dx = -nx * m; dy = -ny * m;                 // sample from the interior → edge magnifies content
      }
      const i = (y * w + x) * 4;
      img.data[i]     = 128 + dx * 127;             // R → X
      img.data[i + 1] = 128 + dy * 127;             // G → Y
      img.data[i + 2] = 128;
      img.data[i + 3] = 255;
    }
  }
  ctx.putImageData(img, 0, 0);
  return c.toDataURL();
}

export const supportsBackdropSVG = () =>
  typeof CSS !== 'undefined' && CSS.supports?.('backdrop-filter', 'url(#a)') &&
  /Chrome|Chromium|Edg\//.test(navigator.userAgent) && !/Firefox/.test(navigator.userAgent);
  // UA check is a *secondary* guard: Safari accepts the declaration syntactically but renders no displacement.
```
Performance: generate once per size (debounce ResizeObserver, `round()` dimensions, cap at ~600×400 and scale up with `preserveAspectRatio="none"`). For fixed-geometry elements (knobs, pills) memoise by `${w}x${h}x${radius}`.

### 4.2 Filter definition

```html
<svg width="0" height="0" aria-hidden="true" style="position:absolute">
  <filter id="lg-refract-1" x="0" y="0" width="100%" height="100%" color-interpolation-filters="sRGB">
    <feImage href="data:image/png;base64,…" x="0" y="0" width="320" height="64"
             preserveAspectRatio="none" result="map"/>
    <feGaussianBlur in="SourceGraphic" stdDeviation="1.5" result="soft"/>   <!-- keep ≤ 3: refraction does the work -->
    <feDisplacementMap in="soft" in2="map" scale="48" xChannelSelector="R" yChannelSelector="G"/>
  </filter>
</svg>
```
```css
.lg--optical {
  backdrop-filter: url(#lg-refract-1) saturate(var(--lg-sat)) brightness(var(--lg-bright));
  /* no -webkit- prefix variant: Safari would drop the whole declaration, which is the desired fallback to F1 */
}
```
Pipeline: `url()` first, then colour functions. Add **chromatic dispersion** for hero-level lenses only: run displacement three times with scales `s`, `s·1.04`, `s·1.08` isolating R/G/B via `feColorMatrix`, then `feBlend mode="screen"`. Subtle (≤ 8% separation) or omit.

Tuning (px scale): rail pill 24–32 · nav bar 32–40 · hero lens 48–64. Bezel ≈ min(24, height × 0.4).

### 4.3 Rules
- Refraction **replaces** most blur. Use `stdDeviation ≤ 3` — large blur kills the optical read.
- Only on elements with **known, mostly static size**. Don't run on full-width fluid containers; cap at ~4 simultaneous.
- Refract content, not emptiness: verify there's high-frequency detail behind it (type, edges, gradients with banding-free contrast).
- Always combine with the F2 rim and shadow — refraction alone looks like a smudge.

---

## 5. Pointer-tracked specular & interior glow (F2/F3)

Light that follows the pointer is the cheapest high-impact "liquid" effect.

```ts
// Attach once to the glass root; update CSS vars only (no re-render).
export function trackLight(el: HTMLElement) {
  let raf = 0;
  const move = (e: PointerEvent) => {
    cancelAnimationFrame(raf);
    raf = requestAnimationFrame(() => {
      const r = el.getBoundingClientRect();
      const x = (e.clientX - r.left) / r.width, y = (e.clientY - r.top) / r.height;
      el.style.setProperty('--mx', `${(x * 100).toFixed(1)}%`);
      el.style.setProperty('--my', `${(y * 100).toFixed(1)}%`);
      el.style.setProperty('--lg-rim-rot', `${((x - .5) * -40 - 35).toFixed(1)}deg`); // rim hot-spot leans toward the pointer
    });
  };
  const leave = () => { el.style.removeProperty('--mx'); el.style.removeProperty('--my'); el.style.removeProperty('--lg-rim-rot'); };
  el.addEventListener('pointermove', move); el.addEventListener('pointerleave', leave);
  return () => { el.removeEventListener('pointermove', move); el.removeEventListener('pointerleave', leave); };
}
```
```css
.lg__glow {                     /* layer inside .lg, z-index -1 */
  position: absolute; inset: 0; border-radius: inherit; pointer-events: none; opacity: 0; z-index: -1;
  background: radial-gradient(180px circle at var(--mx, 50%) var(--my, 0%), rgb(255 255 255 / .28), transparent 60%);
  transition: opacity var(--lg-dur-2) var(--lg-ease-soft);
}
.lg:hover .lg__glow, .lg:focus-within .lg__glow { opacity: 1; }
@media (hover: none) { .lg__glow { display: none; } }
```
Mobile alternative: tilt-driven light via `DeviceOrientationEvent` is optional — never required.

---

## 6. Fallbacks & preference queries (required)

```css
/* 6.1 No backdrop-filter at all → opaque tonal glass look */
@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .lg { background:
          linear-gradient(135deg, rgb(255 255 255 / .35), rgb(255 255 255 / .1)),
          rgb(var(--c-surface-2) / .94); }
}

/* 6.2 User asks for less transparency */
@media (prefers-reduced-transparency: reduce) {
  .lg { -webkit-backdrop-filter: none; backdrop-filter: none;
        background: rgb(var(--c-surface-2) / 1); }
  .lg::before, .lg::after, .lg__glow { display: none; }
}

/* 6.3 High-contrast */
@media (prefers-contrast: more) {
  .lg { --lg-tint-a: .88; --lg-blur: 0px; --lg-rim-lo-a: .5;
        outline: 1px solid rgb(var(--lg-label) / .5); outline-offset: -1px; }
}

/* 6.4 Forced colors (Windows High Contrast) */
@media (forced-colors: active) {
  .lg { background: Canvas; color: CanvasText; border: 1px solid CanvasText; box-shadow: none; backdrop-filter: none; }
  .lg::before, .lg::after { display: none; }
}

/* 6.5 Progressive shape */
@supports (corner-shape: squircle) { .lg { corner-shape: squircle; border-radius: calc(var(--lg-r) * 1.25); } }

/* 6.6 Low-power / small devices: skip the expensive layers */
@media (max-width: 640px), (prefers-reduced-data: reduce) { .lg--optical { backdrop-filter: blur(var(--lg-blur)) saturate(var(--lg-sat)); } }
```
Also a JS tier switch: `document.documentElement.dataset.fidelity = supportsBackdropSVG() ? 'optical' : 'standard'`, with `.lg--optical` honoured only under `[data-fidelity="optical"]`.

---

## 7. Adaptive appearance: backdrop luminance

Prefer **design-time** `data-backdrop="light|dark"` on page regions with CSS:

```css
[data-backdrop="light"] .lg { --lg-tint-rgb: 255 255 255; --lg-label: 12 18 32; --lg-tint-a: .26; --lg-shadow-rgb: 30 40 80; }
[data-backdrop="dark"]  .lg { --lg-tint-rgb: 20 24 40;    --lg-label: 255 255 255; --lg-tint-a: .28; --lg-shadow-rgb: 0 0 0; }
```
Runtime sampling (only for dynamic hero media/video; throttle to ≤ 4 Hz):

```ts
export function sampleLuminance(src: CanvasImageSource, rect: DOMRect, scale = 0.05) {
  const c = new OffscreenCanvas(Math.max(1, rect.width * scale | 0), Math.max(1, rect.height * scale | 0));
  const ctx = c.getContext('2d')!; ctx.drawImage(src, 0, 0, c.width, c.height);
  const d = ctx.getImageData(0, 0, c.width, c.height).data; let s = 0;
  for (let i = 0; i < d.length; i += 4) s += 0.2126 * d[i] + 0.7152 * d[i + 1] + 0.0722 * d[i + 2];
  return s / (d.length / 4) / 255;          // 0..1 → > .6 = light backdrop
}
// Use hysteresis (e.g. flip to dark at .62, back at .48) to avoid flicker. Cross-origin media taints the canvas → catch & fall back.
```

---

## 8. React primitive: `<Glass>`

```tsx
// components/Glass.tsx — tested; this exact primitive powers the showcase page
import { createElement, forwardRef, useEffect, useId, useImperativeHandle, useLayoutEffect, useRef, useState } from 'react'
import type { ButtonHTMLAttributes, CSSProperties, ReactNode } from 'react'
import { makeDisplacementMap, supportsBackdropSVG } from '../lib/displacement'
import { trackLight } from '../lib/light'

type Tier = 'clear' | 'regular' | 'thick' | 'tinted'

export interface GlassProps extends Omit<ButtonHTMLAttributes<HTMLButtonElement>, 'children'> {
  as?: 'div' | 'nav' | 'header' | 'button' | 'aside' | 'section' | 'span'
  tier?: Tier
  radius?: number | 'pill'
  optical?: boolean
  refract?: number
  bezel?: number
  interactive?: boolean
  children?: ReactNode
}

const OPTICAL = typeof window !== 'undefined' && supportsBackdropSVG()

export const Glass = forwardRef<HTMLElement, GlassProps>(function Glass(
  {
    as = 'div',
    tier = 'regular',
    radius = 28,
    optical = false,
    refract = 40,
    bezel = 16,
    interactive = false,
    className = '',
    style,
    children,
    ...rest
  },
  fwd,
) {
  const ref = useRef<HTMLElement>(null)
  useImperativeHandle(fwd, () => ref.current as HTMLElement)
  const id = 'lg' + useId().replace(/[^a-zA-Z0-9]/g, '')
  const [map, setMap] = useState<{ url: string; w: number; h: number } | null>(null)
  const useOptical = optical && OPTICAL

  useLayoutEffect(() => {
    if (!useOptical || !ref.current) return
    const el = ref.current
    let t = 0
    const build = () => {
      const w = Math.round(el.offsetWidth)
      const h = Math.round(el.offsetHeight)
      if (!w || !h) return
      const r = radius === 'pill' ? h / 2 : Math.min(radius, h / 2, w / 2)
      setMap((prev) => {
        const url = makeDisplacementMap({ width: w, height: h, radius: r, bezel: Math.min(bezel, h * 0.45) })
        return prev && prev.url === url ? prev : { url, w, h }
      })
    }
    build()
    const ro = new ResizeObserver(() => {
      clearTimeout(t)
      t = window.setTimeout(build, 120)
    })
    ro.observe(el)
    return () => {
      ro.disconnect()
      clearTimeout(t)
    }
  }, [useOptical, radius, bezel])

  useEffect(() => {
    if (!interactive || !ref.current) return
    return trackLight(ref.current)
  }, [interactive])

  const r = radius === 'pill' ? 9999 : radius
  const optStyle: CSSProperties =
    useOptical && map
      ? { backdropFilter: `url(#${id}) blur(var(--lg-blur)) saturate(var(--lg-sat)) brightness(var(--lg-bright))` }
      : {}

  const el = createElement(
    as,
    {
      ref,
      'data-tier': tier,
      className: `lg ${useOptical && map ? 'lg--optical' : ''} ${interactive ? 'lg-press' : ''} ${className}`.trim(),
      style: { '--lg-r': `${r}px`, ...optStyle, ...style } as CSSProperties,
      ...rest,
    },
    interactive ? <span className="lg__glow" aria-hidden="true" /> : null,
    children,
  )

  return (
    <>
      {useOptical && map && (
        <svg width="0" height="0" aria-hidden="true" style={{ position: 'absolute' }} focusable="false">
          <filter id={id} x="0" y="0" width="100%" height="100%" colorInterpolationFilters="sRGB">
            <feImage href={map.url} x="0" y="0" width={map.w} height={map.h} preserveAspectRatio="none" result="m" />
            <feGaussianBlur in="SourceGraphic" stdDeviation="1.2" result="s" />
            <feDisplacementMap in="s" in2="m" scale={refract} xChannelSelector="R" yChannelSelector="G" />
          </filter>
        </svg>
      )}
      {el}
    </>
  )
})
```
Component rules:
- `Glass` is a **primitive**; `NavBar`, `TabBar`, `Button` etc. compose it and own behaviour/semantics. Never copy its CSS.
- Pass semantic tags via `as` (`nav`, `header`, `button`, `aside`, `section`). Children render directly (no wrapper `div`, so `as="button"` stays valid HTML); the rim/depth/glow layers sit at `z-index: -1` inside the isolated stacking context.
- `lib/light.ts` exports `trackLight` (§5).
- Keep SVG filter ids unique (`useId`). Don't mount a filter per list item.
- Wrap groups in `<GlassGroup>` (one `Glass`, children are plain tonal items) to honour "no glass on glass".

---

## 9. Performance rules

- Budget: ≤ 4 `backdrop-filter` elements per viewport; ≤ 2 using SVG `url()` filters; max backdrop area ≈ 35% of the viewport.
- `backdrop-filter` + large blur radii cost GPU memory; prefer small blur + tint on large panels.
- Promote only moving glass: `will-change: transform` during drags/transitions, remove after (never permanently on many nodes).
- Don't put glass over video with `url()` filters; use plain blur + tint.
- Use `content-visibility: auto` on off-screen content sections, `contain: layout paint` on glass wrappers when safe.
- Avoid `filter: drop-shadow()` on large glass; stacked `box-shadow`s are cheaper and look better.
- Test with 6× CPU throttle and a mid-tier mobile profile; scrolling content under glass must hold 60fps.
- Static backgrounds: render as a single optimised image/gradient layer; avoid animated blurred blobs (`filter: blur(120px)` on animated elements is a common perf killer — pre-bake or use radial-gradients).
