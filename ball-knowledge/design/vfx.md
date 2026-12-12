# Ball Knowledge Daily — VFX Spec

Status: DRAFT (technical-art). Tier colors are proposals pending art-director sign-off; they are
implemented as CSS custom properties so they can be swapped without touching effect code.

Platform: single-page HTML/CSS/JS, no engine, no WebGL. Target: 60 fps on low-end Android
(~2019 Moto G / Galaxy A10 class, Chrome) and iOS Safari 15+.

---

## 1. Effect architecture

Three layers, cheapest first:

| Layer | Tech | Used for |
|---|---|---|
| L1 – Element FX | CSS keyframes on `transform` / `opacity` only | answer-chip pop, shake, ring ripple, net snap, glow pulse |
| L2 – Overlay FX | One fixed, `pointer-events:none` `<div>` with CSS gradients | screen flash, vignette tint, spotlight sweep |
| L3 – Particles | One full-screen `<canvas>` (2D context), pooled particles, single rAF loop | sparks, confetti, net shreds, end-of-day burst |

Rules:
- Animate only `transform` and `opacity` (compositor-only). Never animate `box-shadow`, `filter: blur()`,
  `width/height`, `top/left`, or `background-position` per frame. Glow = a pre-rendered pseudo-element
  with a static `box-shadow`/radial-gradient whose *opacity* is animated.
- The canvas exists once, sized to the viewport at `devicePixelRatio` capped at 2, and is cleared
  and idle (rAF stopped) when no particles are alive.
- All effects are triggered from one entry point: `vfx.play(name, anchorEl)`. Gameplay code never
  touches classes/canvas directly.

### Tier colour tokens (proposal — art-director to confirm)

```css
:root {
  --bk-orange: #FF7A1A;   /* brand accent (from brief) */
  --tier-1: #9FB3C8;      /* Layup        – cool hardwood-light grey-blue */
  --tier-2: #3DDC97;      /* Mid-range    – court green */
  --tier-3: #3BA4FF;      /* Three        – arena blue */
  --tier-4: #B26BFF;      /* Deep three   – purple */
  --tier-5: #FFC23D;      /* Logo/Buzzer  – gold, paired with --bk-orange */
  --miss:   #E5484D;      /* Brick        – red */
}
```
Colour is never the only signal: each tier also has a label ("LAYUP", "MID-RANGE", "THREE",
"DEEP THREE", "LOGO SHOT") and an escalating effect, for colour-blind players.

---

## 2. Correct-answer reveals (escalating)

Common to all tiers: the answer chip enters with a scale pop and the tier label stamps in.
Higher tiers *add* to lower tiers' effects rather than replacing them, so escalation reads clearly.

| Tier | Name | Colour | Effect stack | Total duration | Particles (max) |
|---|---|---|---|---|---|
| 1 | Layup (most common) | `--tier-1` | Chip pop (scale 0.9→1.04→1) + one thin "swish" ring ripple | 450 ms | 0 |
| 2 | Mid-range | `--tier-2` | T1 + net-snap (chip squash-stretch on Y) + soft glow pulse | 650 ms | 0 |
| 3 | Three | `--tier-3` | T2 + double ripple + small spark burst from chip | 900 ms | 24 |
| 4 | Deep three | `--tier-4` | T3 + edge vignette tint flash + bigger spark burst + label shimmer | 1200 ms | 60 |
| 5 | Logo / buzzer-beater (rarest) | `--tier-5` + `--bk-orange` | T4 + white→gold screen flash, "shot-clock 0.0" flash on label, confetti rain, 1 light haptic | 1800 ms | 140 |

Input is never blocked longer than 300 ms by any reveal; effects continue playing while the
player types the next answer (the canvas sits above but has `pointer-events:none`).

### Per-effect details

**Chip pop (all tiers)** — 250 ms, `cubic-bezier(.34,1.56,.64,1)` (overshoot "back-out").
```css
@keyframes bk-pop { 0%{transform:scale(.9);opacity:0} 60%{transform:scale(1.04);opacity:1} 100%{transform:scale(1)} }
```

**Swish ripple (T1+)** — a `::after` ring (border 2px tier colour) scaling 0.6→1.8, opacity 0.8→0,
400 ms, `cubic-bezier(.22,1,.36,1)` (ease-out-quint). T3+ add a second ring delayed 120 ms.

**Net snap (T2+)** — chip `scaleY 1 → 0.92 → 1.06 → 1` with `scaleX` inverse, 300 ms, starts at
150 ms. Reads as the net whipping. Optional: 3 short vertical "net string" lines in the chip's
`::before` sliding down 8px and fading (CSS only).

**Glow pulse (T2+)** — pseudo-element behind the chip with a static
`box-shadow: 0 0 24px 4px var(--tier-color)`; animate its opacity 0→0.9→0.35 (rests faintly lit
for that answer in the list). 500 ms ease-out.

**Spark burst (T3, T4)** — canvas. Emit from chip centre; radial velocity 180–420 px/s, gravity
600 px/s², drag 0.92/frame-equivalent, life 450–700 ms, size 2–3 px (CSS px), drawn as short
streaks (line from pos to pos−vel·0.02) in tier colour + 20% white. T3: 24 sparks. T4: 60 sparks
in two waves (40 at 0 ms, 20 at 150 ms).

**Vignette tint (T4+)** — L2 overlay with
`background: radial-gradient(ellipse at center, transparent 55%, var(--tier-color) 140%)`;
opacity 0→0.45→0 over 600 ms. Static gradient, opacity-only animation.

**Label shimmer (T4+)** — label text with a `linear-gradient` mask/background clipped to text;
animate a `transform: translateX` of a highlight pseudo-element (not `background-position`), 700 ms.

**Screen flash (T5)** — L2 overlay, solid `#FFF8E6` then gold: opacity 0→0.55 in 60 ms, →0 over
340 ms ease-out. Peak opacity capped at 0.55 and a single flash only (photosensitivity: never more
than 3 flashes per second, never full-white full-screen).

**Confetti rain (T5)** — canvas, 120 pieces + 20 sparks at the chip. Confetti spawns across the top
edge, size 6×10 px rectangles, colours sampled from {tier-5, bk-orange, white, tier-3}; fall
140–260 px/s, sway `sin(t·ω)` amplitude 20–40 px, rotation via a 2-frame "flip" (scaleY = cos(angle))
— no per-piece canvas `rotate()` matrix needed beyond one `setTransform`. Life 1400–1800 ms;
fade the last 300 ms.

**Haptic (T5 only)** — `navigator.vibrate?.(30)` where supported (no-op on iOS). Skip under
reduced motion.

---

## 3. Wrong answer — "Brick / rim-out"

| Element | Spec |
|---|---|
| Input shake | `translateX` 0 → −8 → 7 → −5 → 3 → 0 px, 320 ms, `ease-out` |
| Rim clank | Strike icon (basketball) drops in, bounces once off an invisible rim: `translateY` −12→0→−5→0, rotate 0→25°, 380 ms |
| Tint | Input border flashes `--miss`, 1 pulse, opacity-animated pseudo-element, 300 ms |
| Particles | 6 small dull-orange "dust" chips off the rim point, gravity-heavy, life 350 ms |
| Total | 400 ms, input re-enabled immediately (focus kept) |

Escalation by strike count: strike 2 adds a faint red edge vignette (opacity 0.25, 400 ms).
Final strike (game over) uses the end-of-day sequence below in its "missed" variant.
No screen flash on wrong answers; the miss should feel firm but not punishing.

---

## 4. End-of-day effect

Triggered on completion (all answers in, or out of strikes). Sequence ~2.4 s total, tappable to skip.

1. **Buzzer (0–300 ms)** — L2 overlay dims the board to 40% (opacity animation on a dark layer);
   shot-clock-style "0.0" stamps in, scale 1.3→1, 250 ms back-out.
2. **Score tally (300–1500 ms)** — answer chips re-glow one by one in their tier colours,
   80 ms stagger (CSS `animation-delay` via `--i` custom property). Score number counts up
   (JS, `textContent` updates at most every 50 ms; ease-out-cubic).
3. **Finale (1500–2400 ms)**, variant by result:
   - *Best answer tier 4–5 or perfect day*: arena spotlight sweep (two rotated linear-gradient
     beams, `transform: rotate` −20°→20°, 900 ms) + confetti 100 pieces.
   - *Tier 1–3 best*: single soft orange glow behind the score + 30 sparks.
   - *Struck out*: no particles; the ball rolls off the rim (icon `translateX` + rotate, 600 ms),
     muted tint. Still positive copy — not a fail-state flash.
4. Share card appears statically (no VFX on the share card itself; it must screenshot cleanly).

---

## 5. Particle system (canvas)

~120 lines of JS, no library. Key points:

- **Pool, don't allocate.** Fixed pool of `MAX_PARTICLES` objects (struct-of-arrays with
  `Float32Array`s is ideal) created at load; emit claims dead slots, never `new` in the loop.
- **One loop.** rAF runs only while `alive > 0`; stops itself when the last particle dies.
- **Delta time** clamped to 33 ms so a hitch doesn't teleport particles.
- **Batch draws by colour.** Sort-free: iterate per colour bucket, one `beginPath()` per colour,
  many `rect()`/`moveTo/lineTo`, one `fill()`/`stroke()`. No `shadowBlur` (very slow on mobile
  canvas). No per-particle `save()/restore()`.
- **Glow without shadowBlur**: for sparks use `globalCompositeOperation = 'lighter'` only on T4/T5
  and only on high tier quality.
- Canvas DPR capped at 2 (1.5 on low tier); canvas resized on `resize` only, debounced.

```js
const MAX = 200;                       // hard cap, all effects combined
const px = new Float32Array(MAX), py = new Float32Array(MAX),
      vx = new Float32Array(MAX), vy = new Float32Array(MAX),
      life = new Float32Array(MAX), ttl = new Float32Array(MAX);
const col = new Uint8Array(MAX), kind = new Uint8Array(MAX);
let alive = 0, running = false, last = 0;

function emit(n, x, y, cfg) {
  n = Math.min(n, Math.round(n * quality.particleScale));
  for (let i = 0; i < MAX && n > 0; i++) if (life[i] <= 0) { /* init slot i from cfg */ n--; alive++; }
  if (!running) { running = true; last = performance.now(); requestAnimationFrame(tick); }
}
function tick(now) {
  const dt = Math.min(now - last, 33) / 1000; last = now;
  ctx.clearRect(0, 0, w, h);
  // update + draw by colour bucket ...
  if (alive > 0) requestAnimationFrame(tick); else running = false;
}
```

---

## 6. Performance budget (low-end phone, 60 fps = 16.7 ms frame)

These are this doc's proposed budgets; the brief only fixes "60 fps on low-end phones".

| Budget | Limit |
|---|---|
| Frame time spent in VFX JS (update+draw) | ≤ 3 ms at peak (T5 confetti) on a mid/low Android |
| Live canvas particles, hard cap (all effects combined) | 200 (high), 100 (low tier); T5 uses 140 |
| Simultaneous CSS animations | ≤ 12 elements animating at once (end-of-day stagger included) |
| Full-screen overlay layers | ≤ 2 composited at once (dim + flash/vignette) |
| Overdraw | Full-screen overlays only at < 0.6 opacity and < 600 ms; never stack flash + vignette + spotlight simultaneously |
| `will-change` | Applied only via the animating class, removed on `animationend`; never globally |
| Canvas | 1 instance, DPR ≤ 2, idle (no rAF) when empty |
| Memory | No images/sprites needed; all FX procedural. If a sprite is added later: single ≤ 256×256 atlas |

**Quality tiers (auto):** start "high"; if the rolling average frame time over the first effect
exceeds 20 ms (measured in the rAF loop), drop to "low" for the session:
- low: `particleScale = 0.5`, DPR 1.5, no `'lighter'` blending, spotlight sweep replaced by static glow.
Also start "low" if `navigator.hardwareConcurrency <= 4 && navigator.deviceMemory <= 2` (where available).

**Reductions if over budget (in order):** halve emission counts (particle cap), shorten life
(fewer simultaneous live particles), drop streak rendering for dots (fewer path ops), drop
`'lighter'` blending (fill cost), lower DPR (fill-rate / overdraw).

---

## 7. Reduced motion

`@media (prefers-reduced-motion: reduce)` and a matching JS check
(`matchMedia('(prefers-reduced-motion: reduce)')`, listened to for changes). Also expose an in-game
"Reduce effects" toggle that sets the same mode.

In reduced mode:
- **No particles** (canvas never starts), no shake, no screen flash, no spotlight sweep, no haptics.
- Replace motion with **colour/opacity crossfades ≤ 200 ms**: chip fades in, tier glow fades on
  and stays, tier label appears statically.
- Wrong answer: border turns `--miss` for 600 ms + strike icon fades in (no shake/bounce).
- End-of-day: chips glow in together (no stagger), score shows final value immediately.
- Tier is still communicated by colour + label text + (T5) a static gold badge.

```css
@media (prefers-reduced-motion: reduce) {
  .bk-fx, .bk-fx::before, .bk-fx::after {
    animation-duration: 1ms !important; animation-iteration-count: 1 !important;
  }
  .bk-fx--shake, .bk-fx--flash { animation: none !important; }
}
```

---

## 8. Open questions

1. Tier colours above are technical placeholders — **art-director** to approve or replace.
2. Is there audio? Timings here (e.g. T5 flash at 0 ms, chip pop at 0 ms) should align with SFX
   hits if sound is added.
3. Should the T5 reveal pause the input for the full 1.8 s as a "moment", or keep input live
   (current spec: live)? Game-design call.
4. Share card: confirm it is static (no animated capture).
