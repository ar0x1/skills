# Components

Every component: **purpose → material → rules → code**. All compose the `.lg` / `<Glass>` primitive and the tokens.
Shared rules for **all** interactive glass:

- Hit area ≥ 44×44px (extend with `::after { inset: -6px }` if visual is smaller).
- States: rest · hover (+specular) · pressed (scale .96, shadow ↓) · focus-visible (ring) · disabled (opacity .45, no light, `aria-disabled`).
- Glyphs/labels use `--lg-label*`; active = tinted glass or accent glyph, not a glow.
- Text never sits directly on `clear` glass over busy imagery without a scrim.

```css
/* shared interaction layer */
.lg-press { transition: transform var(--lg-dur-2) var(--lg-ease-emph), box-shadow var(--lg-dur-2) var(--lg-ease-soft); touch-action: manipulation; -webkit-tap-highlight-color: transparent; }
.lg-press:hover  { --lg-rim-hi-a: 1; }
.lg-press:active { transform: scale(.96); box-shadow: var(--lg-shadow-1); }
.lg-press:focus-visible { outline: none; box-shadow: var(--focus-ring), var(--lg-shadow-2); }
.lg-press:disabled, [aria-disabled="true"] { opacity: .45; pointer-events: none; }
```

---

## 1. Navigation bar (top, floating)
**Purpose:** global wayfinding that floats over the hero without covering it.
**Material:** `regular` capsule, optical on Chromium. Starts `clear`-ish at scroll 0 and **thickens** with scroll (§motion 6).
**Rules:** ≤ 5 items; inset 16–24px from top/sides; max-width 960px centred (don't span 100% — a full-width glass slab is a header, not Liquid Glass); logo left, 1 primary action right as **tinted** pill; collapse to a morphing menu button < 720px.
```html
<header class="nav lg lg--optical" data-tier="regular" style="--lg-r:999px">
  <a class="nav__brand" href="/">Brand</a>
  <nav aria-label="Primary"><ul>…<li><a aria-current="page">Work</a></li></ul></nav>
  <a class="btn btn--tinted" href="#start">Start</a>
</header>
```
```css
.nav { position: fixed; inset: 16px 0 auto; margin-inline: auto; width: min(960px, calc(100% - 32px));
       display: flex; align-items: center; gap: 24px; padding: 8px 8px 8px 20px; z-index: 20; }
.nav a { padding: 8px 14px; border-radius: 999px; font: 550 14px/1 var(--font-ui); }
.nav a[aria-current="page"] { background: rgb(var(--lg-label) / .10); }  /* tonal; no second glass layer */
```

## 2. Sidebar
**Purpose:** persistent navigation in apps/dashboards.
**Material:** `thick` inset floating panel (not edge-to-edge): 12px from edges, radius 28. Items are **tonal** (no nested blur). Selected item = tinted fill that *slides* between rows (shared element).
**Rules:** width 248–280px; collapsible to a 72px icon rail (morph width, labels fade); section labels `--lg-label-3` 12px/600 uppercase tracking .06em; content area scrolls *under* it so the glass has something to refract.

## 3. Tab bar (bottom, mobile-first)
**Purpose:** top-level switching (3–5 destinations).
**Material:** `regular` capsule floating 12px above safe area; **selection lens**: a tinted/clear glass pill that slides and stretches between tabs (the signature interaction).
**Rules:** icon 24 + label 11px/600; selected icon filled + accent; pill spring-slides; drag across tabs to scrub (pointer capture). `role="tablist"`, arrow-key roving tabindex.
```tsx
function TabBar({ tabs, value, onChange }: Props) {
  const refs = useRef<Record<string, HTMLButtonElement | null>>({});
  const [lens, setLens] = useState({ x: 0, w: 0 });
  useLayoutEffect(() => { const el = refs.current[value]!; setLens({ x: el.offsetLeft, w: el.offsetWidth }); }, [value]);
  return (
    <Glass as="div" role="tablist" radius="pill" optical className="tabbar">
      <span className="tabbar__lens" style={{ transform: `translateX(${lens.x}px)`, width: lens.w }} aria-hidden />
      {tabs.map(t => (
        <button key={t.id} role="tab" aria-selected={t.id === value} ref={el => (refs.current[t.id] = el)}
                onClick={() => onChange(t.id)} className="tabbar__tab">{t.icon}<span>{t.label}</span></button>
      ))}
    </Glass>);
}
```
```css
.tabbar { position: relative; display: flex; padding: 4px; gap: 2px; }
.tabbar__lens { position: absolute; inset-block: 4px; left: 0; border-radius: 999px;
  background: linear-gradient(180deg, rgb(255 255 255 / .35), rgb(255 255 255 / .12));
  box-shadow: inset 0 1px 0 rgb(255 255 255 / .8), inset 0 -1px 0 rgb(0 0 0 / .08), 0 4px 12px rgb(var(--lg-shadow-rgb) / .18);
  transition: transform 460ms var(--lg-ease-spring), width 460ms var(--lg-ease-emph); }
```

## 4. Toolbar
**Purpose:** contextual actions for the current content (editor, map, media).
**Material:** one `regular` capsule or rounded-rect per **action group**. Groups are separated by 8–12px gaps (not dividers). Inside a group items share one body with hairline separators (`rgb(var(--lg-label)/.12)`, 1px × 16px).
**Rules:** primary action is tinted; destructive uses icon-red, never red glass; overflow collapses into a "more" morph menu.

## 5. Buttons
Three kinds, one hierarchy:
| Kind | Material | Use |
|---|---|---|
| **Glass** (default) | `regular`/`clear` | Secondary & toolbar actions |
| **Tinted** | `tinted` (accent) | The one primary action per region |
| **Prominent solid** | opaque accent, subtle top highlight | Conversion-critical CTA when contrast is paramount |

Sizes: 32 / 40 / 48 / 56px height, capsule, label 15px/600, icon 20px, gap 8px, padding-inline 18–24px. Icon-only: square capsule 44px.
```css
.btn { composes: lg lg-press; display: inline-flex; align-items: center; gap: 8px; height: 44px; padding-inline: 20px;
       --lg-r: 999px; font: 600 15px/1 var(--font-ui); cursor: pointer; border: 0; }
.btn--tinted { --lg-tint-rgb: var(--accent); --lg-tint-a: .62; color: rgb(var(--accent-contrast)); text-shadow: 0 1px 1px rgb(0 0 0 / .18); }
```
Loading: swap label for a 16px arc spinner *inside the same width* (no layout shift). Success: morph to ✓ for 1.2s.

## 6. Floating action button (FAB)
**Purpose:** the single most important creation action on a screen.
**Material:** `tinted` or `clear` circle, 56–64px, optical lens. Anchored 20px from bottom-right (above tab bar).
**Behavior:** **expands** into a radial/linear action cluster (morph: same surface grows & splits via gooey filter, children spring in staggered 30ms). Scroll down → contracts to icon-only; scroll up → expands to icon + label. `aria-expanded`, Esc closes, focus moves to first action.

## 7. Cards & contextual surfaces
**Rule zero:** *content cards are not glass.* Use opaque `--c-surface` with a soft shadow and concentric radii.
Glass is allowed **on top of a card** as a floating caption/chips/overlay controls, especially over imagery:
```html
<article class="card">  <!-- solid -->
  <img src="…" alt="…">
  <div class="card__chrome lg" data-tier="clear" style="--lg-r:999px"><button>♡</button><button>↗</button></div>
  <div class="card__caption lg" data-tier="regular" style="--lg-r:20px">Title · Meta</div>
</article>
```
Contextual surface (selection bar, inline formatting, row actions) = small glass that appears near the target with an arrow-less, anchored morph.

## 8. Dialogs & modals
**Purpose:** interrupt for decisions.
**Material:** `thick` rounded-rect (radius 32), max-width 420 (alert) / 560 (form); backdrop = dim (`rgb(0 0 0/.28)`) **plus** blur(6px) on the page, *not* glass-on-glass. Dialog body text is on thick tint (≥ 52% alpha).
**Rules:** use `<dialog>` + `showModal()` (focus trap, Esc, inert free); entry: scale .94→1 + opacity, 320ms emph; the trigger's rect is the transform-origin (shared anchor). Buttons: right-aligned (or stacked on mobile), primary tinted, destructive text-red on glass. Focus the least destructive control.

## 9. Dropdown menus & popovers
**Purpose:** secondary choices anchored to a trigger.
**Material:** `regular` (or `thick` for text-dense), radius 20, padding 6, items radius 14 (concentric).
**Behavior:** morphs out of the trigger (scale from trigger origin .85→1, opacity, 240ms emph); hover highlight is a tonal pill that **glides** between items; keyboard: ↑↓ Home End, type-ahead, Esc returns focus. Use the Popover API + CSS anchor positioning where available (`popover`, `anchor-name`, `position-anchor`, `position-try-fallbacks: flip-block`), JS positioning fallback.
```css
.menu { padding: 6px; min-width: 220px; --lg-r: 20px; }
.menu [role="menuitem"] { display: flex; gap: 10px; align-items: center; padding: 10px 12px; border-radius: 14px; }
.menu [role="menuitem"][data-active] { background: rgb(var(--lg-label) / .08); }
.menu hr { border: 0; height: 1px; margin: 6px 8px; background: rgb(var(--lg-label) / .10); }
```

## 10. Search interface
**Purpose:** fastest path to anything.
**Material:** idle: icon-only capsule in toolbar → **expands** (morph width 44→min(560px,100%)) into a `regular` field; results panel is `thick`, attached 8px below with matching radius, grouped sections with sticky 12px labels.
**Rules:** `role="combobox"` + `aria-controls` + `aria-activedescendant`; ⌘K / `/` to open; highlight matched substrings in weight 700 (not colour only); empty state has a suggestion list; recent items first; clear button appears with spring scale-in; results appear ≤ 100ms (optimistic), skeletons are tonal shimmer (not glass).

## 11. Input fields
**Purpose:** data entry with maximum legibility.
**Material:** **recessed**, not floating: a *tonal inset* (`rgb(var(--lg-label)/.06)`, inner top shadow) inside glass containers; on opaque pages use plain solid fields. Glass inputs only for single-field floating contexts (search, composer).
**Rules:** height 44–52, radius 14–16 (or pill for search); label above (13px/600 `--lg-label-2`), never placeholder-as-label; focus: ring + rim brightens; error: 1.5px red inner ring + message with icon, `aria-invalid` + `aria-describedby`; autofill styled to tokens.
```css
.field { height: 48px; padding-inline: 16px; border-radius: 16px; border: 0; color: inherit;
  background: rgb(var(--lg-label) / .06); box-shadow: inset 0 1px 2px rgb(var(--lg-shadow-rgb) / .18), inset 0 0 0 1px rgb(var(--lg-label) / .06);
  transition: box-shadow var(--lg-dur-2) var(--lg-ease-soft), background var(--lg-dur-2) linear; }
.field::placeholder { color: rgb(var(--lg-label) / .5); }   /* ≥ 4.5:1 check on tint */
.field:focus-visible { outline: 0; background: rgb(var(--lg-label) / .09); box-shadow: inset 0 1px 2px rgb(var(--lg-shadow-rgb) / .18), var(--focus-ring); }
```

## 12. Toggles & switches (the best place to show off the lens)
**Purpose:** binary setting.
**Material:** track = recessed tonal capsule (on = accent fill); **knob = clear glass lens** that refracts the track beneath it.
**Behavior:** 64×28 track / 40×24 knob (wider than tall — a "lozenge" like iOS 26). On press the knob **stretches** (+10px width, scale-y .94) and becomes more transparent (reveals track); on release springs to position; drag with pointer capture, snap at 50%. `role="switch"`, `aria-checked`, Space toggles. Native `<input type="checkbox" role="switch">` underneath for forms/AT.
```css
.sw { position: relative; width: 64px; height: 28px; border-radius: 999px; background: rgb(var(--lg-label) / .18); transition: background var(--lg-dur-3) var(--lg-ease-soft); }
.sw[aria-checked="true"] { background: rgb(52 199 89); }                    /* semantic on = green or accent */
.sw__knob { position: absolute; top: 50%; left: 2px; width: 40px; height: 24px; translate: 0 -50%; border-radius: 999px;
  background: rgb(255 255 255 / .92); box-shadow: inset 0 1px 0 #fff, 0 2px 6px rgb(0 0 0 / .25);
  transition: left 380ms var(--lg-ease-spring), width 200ms var(--lg-ease-emph), background 200ms; }
.sw:active .sw__knob { width: 48px; background: rgb(255 255 255 / .55); }  /* stretches and turns to glass */
.sw[aria-checked="true"] .sw__knob { left: calc(100% - 42px); }
.sw:active[aria-checked="true"] .sw__knob { left: calc(100% - 50px); }
```
(At F3, make the knob a real `<Glass tier="clear" optical bezel={10}>` and drop the near-opaque white.)

## 13. Notifications & toasts
**Purpose:** transient, non-blocking feedback.
**Material:** `regular`/`thick` capsule-ish (radius 22), max-width 380, top-centre (desktop) or above tab bar (mobile). Leading status glyph in a semantic tinted circle.
**Behavior:** enter: slide-down 12px + scale .96→1 + fade (420ms spring); stacked toasts compress behind the lead (scale .94, y −8px, opacity .7); swipe/click to dismiss; auto-dismiss 4–6s paused on hover/focus; `role="status"` (`alert` for errors); action button inside is text-tinted.
Max 3 visible. Never use glass toasts to carry long copy.

## 14. Tooltips
**Purpose:** name an icon-only control or give short help (≤ 8 words).
**Material:** `thick` mini pill (radius 10–12, padding 6×10, 12px/600). Appears after 400ms hover/focus, instantly if another tooltip is open. 4px offset, no arrow (glass edge is its own pointer), `role="tooltip"` + `aria-describedby`; dismiss on Esc; never hover-only on touch (use long-press or visible labels).

## 15. Media player
**Purpose:** transport controls over artwork/video.
**Material:** artwork is the content layer, **full-bleed and solid**. Controls float in a `clear` (or `regular` when text-heavy) glass capsule/rounded-rect at the bottom with **artwork-adaptive tint** (`color-mix` with the dominant colour at 18%).
**Anatomy:** title/artist (label 600/500) · scrubber · transport (play primary 56px circle, prev/next 44px) · volume/AirPlay secondary.
**Rules:** scrubber track `rgb(var(--lg-label)/.25)` with fill `--lg-label` and a glass-lens thumb that enlarges on drag (+timestamp bubble); play/pause **morphs** (path interpolation or scale-swap, 220ms); buffering = arc around play; compact "mini player" docks above tab bar and expands to full-screen by shared-element transition; keyboard: Space, ←/→ ±5s, ↑/↓ volume, `M`.
Over video use `clear` + blur-only fallback (no SVG refraction) and auto-hide chrome after 3s idle.

## 16. Dashboard controls
**Purpose:** filter/segment/compare **without** burying data.
**Material:** content (charts, KPI cards, tables) is **solid**. Glass is the **control layer** floating above: a segmented control (time range), filter pills, a sticky "view options" toolbar, a hover **inspector** (chart tooltip) that is `thick` glass.
- **Segmented control:** capsule with sliding glass lens thumb (as tab bar); 2–5 options; `role="radiogroup"`; arrow keys.
- **Chart inspector:** follows pointer with spring lag (stiffness high, 60–90ms); shows value in `tabular-nums`, 12–14px; connects to datum with a 1px line, not a glow.
- **Slider:** 4px recessed track, fill accent, glass-lens thumb 28px that expands to 36 and shows a value bubble on drag; `role="slider"`, arrow/PageUp/PageDown/Home/End.
- **KPI tiles:** solid; deltas use semantic colour + arrow glyph (not colour alone).
- Dense data must remain legible when scrolled under the floating bar — the bar thickens (§motion 6).

---

## Composition patterns

- **Hero + floating nav + tab/CTA:** big expressive type & imagery (content), glass nav (chrome) and one tinted CTA. 3 glass surfaces max.
- **App shell:** floating thick sidebar (glass), solid canvas with scrolling cards, floating toolbar (glass) top-right, contextual inspector (glass) appears on selection.
- **Mobile:** solid scrolling content, glass tab bar + glass nav title that morphs on scroll, bottom sheet detents with `thick` glass that becomes more opaque as it expands (clear at small detent → thick at full).
- **Media/immersive:** artwork-first, clear glass transport, adaptive tint, auto-hide chrome.
