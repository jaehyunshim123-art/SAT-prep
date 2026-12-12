# Ball Knowledge Daily: Art & Animation Direction

Status: DRAFT (pending approval) | Owner: Art Director | Date: 2026-12-12

## 1. Visual Pillars

1. **Night-game hardwood.** The page should feel like a lit court in a dark arena: warm floor, dark stands, one spotlight on the question.
2. **Readable first.** Trivia is text. Motion and texture never compete with the prompt or the input field.
3. **Rarity you can feel.** Each tier gets a distinct shot, sound-moment and color so a rare answer feels like a highlight-reel play.
4. **Short and snappy.** No animation blocks input for more than about 1.4 s; the player can always type the next answer.

## 2. Palette

All text/background pairs below meet WCAG AA (4.5:1) at body size unless marked "large only".

### Core

| Token | Hex | Use |
|---|---|---|
| `--arena-night` | `#0E1116` | Page background (stands in darkness) |
| `--arena-deep` | `#161B22` | Card base, sheets |
| `--court-line` | `#2A313C` | Dividers, input border, inactive chips |
| `--hardwood` | `#C8894B` | Court floor band, accents |
| `--hardwood-dark` | `#8A5A2B` | Floor grain, shadow on wood |
| `--ball-orange` | `#E8702A` | Basketball, primary button, focus ring |
| `--ball-seam` | `#2B1A10` | Ball seams |
| `--rim-red` | `#D9442B` | Rim, net shadow |
| `--net-white` | `#F2F0EA` | Net strokes, primary text |
| `--text-muted` | `#9AA4B2` | Secondary text, hints |
| `--spotlight` | `#FFE9B8` | Spotlight glow (used at 6–12% opacity only) |

### Feedback

| Token | Hex | Use |
|---|---|---|
| `--correct` | `#3CCB7F` | Correct flash, check icon |
| `--strike` | `#FF4D4F` | Strike X, error shake tint |
| `--warning` | `#FFB020` | Last-strike warning |

### Tier colors (rarity ladder)

Each tier color is paired with a label word and icon so meaning never relies on color alone.

| Tier | Name | Hex | Icon idea |
|---|---|---|---|
| 1 | Layup | `#8FA3B8` (slate) | single dot |
| 2 | Mid-Range | `#4FB3E8` (sky) | two dots |
| 3 | Three | `#7C5CFF` (violet) | "3" |
| 4 | Deep Three | `#FF8A1F` (flame) | flame |
| 5 | Logo / Buzzer-Beater | `#FFD23F` (gold) + `#FFF6D6` shine | clock / star |

Badge text on tier fills: `#0E1116` on tiers 1, 2, 4, 5; `#FFFFFF` on tier 3 (violet).

## 3. Typography

No Google Fonts, no downloads. System stacks only.

| Role | Stack | Size (mobile) | Weight |
|---|---|---|---|
| Display / scoreboard numbers | `"Impact", "Haettenschweiler", "Arial Narrow Bold", "Oswald", system-ui, sans-serif` | 40–56 px | 700 / condensed |
| Prompt | `system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif` | 22–24 px, line-height 1.3 | 700 |
| Body / chips / input | same system-ui stack | 16–17 px (16 min on input to stop iOS zoom) | 500–600 |
| Tier badge labels | same system-ui stack, `text-transform: uppercase; letter-spacing: 0.08em` | 12–13 px | 800 |
| Score counter | display stack with `font-variant-numeric: tabular-nums` | 32–48 px | 700 |

Rule: the condensed display face is for numbers and the logo only, never for the prompt.

## 4. Arena / Hardwood Night Look

Layout (portrait, top to bottom): header bar (date, streak, strikes) / court scene (about 34% of viewport height) / prompt card / input + submit / answer chips list.

- **Background:** `--arena-night` with a radial "spotlight" gradient centered above the hoop: `radial-gradient(ellipse at 50% 0%, rgba(255,233,184,0.10), transparent 60%)`.
- **Stands:** optional faint dotted pattern (crowd) at 4% opacity in the top band. Static; no animated crowd.
- **Court:** a perspective trapezoid floor at the bottom of the court scene, filled with a linear gradient `#C8894B → #8A5A2B` plus 2–3 px vertical plank lines at 8% opacity. Painted lines in `#F2F0EA` at 70%: free-throw lane, three-point arc, half-court logo circle. These lines double as shot-origin markers.
- **Hoop:** backboard (white outline, 2 px, rounded 4 px) with red square, `--rim-red` rim as a flattened ellipse, net as 6–8 SVG strokes.
- **Lighting:** single top light. Ball gets a soft drop shadow ellipse on the floor that scales with height (smaller and fainter when the ball is high).
- No photorealism, no gradients on text, no glow on body copy.

### Card style

- Background `--arena-deep`, 1 px border `--court-line`, radius 16 px, padding 20 px.
- Shadow: `0 8px 24px rgba(0,0,0,0.45)`.
- Top edge accent: 3 px bar in `--ball-orange` (prompt card) or tier color (result cards).
- Answer chips: pill, radius 999 px, height 36 px, `--court-line` fill, tier-colored 4 px left dot + label badge.
- Buttons: primary = `--ball-orange` fill, `#0E1116` text, radius 12 px, min tap target 48x48 px.

## 5. Rendering Approach: SVG + CSS (with Web Animations API)

**Decision: inline SVG for the court scene, animated with CSS keyframes and the Web Animations API (WAAPI). No canvas.**

Reasons:
- One ball, one hoop, a few frames of motion: well within SVG/compositor budget.
- Animating `transform` and `opacity` only keeps it on the GPU compositor on low-end phones.
- SVG scales crisply at any DPR and stays in the DOM for accessibility (`aria-hidden="true"` on the scene; outcomes announced via a live region).
- WAAPI lets JS pick per-tier keyframes and await `animation.finished` to sequence the badge pop.

Canvas would only be worth it for particle-heavy effects; the tier-5 confetti stays small (12–16 SVG/DOM elements) so it is not needed.

### Arc technique

Split the parabola into two nested elements so each axis gets its own easing (standard trick for a true-looking arc):

- Outer wrapper `.ball-x`: animates `translateX` with `linear` (constant horizontal velocity).
- Inner `.ball-y`: animates `translateY` in two segments: rise with `cubic-bezier(0.33, 0, 0.67, 1)` start-fast/ease-out to apex, fall with `cubic-bezier(0.33, 0, 0.67, 1)` reversed feel, approximated in one keyframe set as apex at the midpoint offset (see per-tier apex offset).
- Innermost `.ball-spin`: `rotate` backspin, linear.
- `.ball-scale`: slight `scale` down as the ball moves "away" toward the hoop (depth cue): 1.0 to 0.72.

Rise easing: `cubic-bezier(0.25, 0.6, 0.45, 1)` (decelerating). Fall easing: `cubic-bezier(0.55, 0, 0.75, 0.4)` (accelerating). Apply per keyframe using WAAPI `easing` on each keyframe.

## 6. Ball-Shot Animation (on Submit)

Sequence for every submit:
1. **Input lock + release** (0–80 ms): submit button press scale 0.96, ball appears at the shot origin with a 1-frame "gather" squash (scaleY 0.92, scaleX 1.06) over 80 ms `ease-out`.
2. **Flight** (per tier, below).
3. **Outcome** (make or miss, below).
4. **Badge pop** fires at the moment the ball passes the rim (not after the net settles) so feedback feels instant.

Server/answer grading resolves before the shot starts, so the shot type is known at launch. If grading is slow (>150 ms), show the gather pose and hold; do not start a flight that might need to change.

### Per-tier shots

Origin positions are expressed as % of court-scene width from the hoop. Apex is height above the rim in % of scene height.

| Tier | Shot | Origin | Apex | Flight | Make style | Total to badge |
|---|---|---|---|---|---|---|
| 1 Layup | Short underhand off glass | 15% left, near block | 10% | 420 ms | Kisses backboard square, drops in; net ripple small | ~520 ms |
| 2 Mid-Range | Elbow jumper | 30% | 22% | 560 ms | Rolls front rim 1 small hop (6 px, 90 ms), drops | ~700 ms |
| 3 Three | Wing three | 50%, at arc line | 32% | 700 ms | Clean drop, medium net ripple | ~780 ms |
| 4 Deep Three | Step-back from well beyond arc | 70% | 40% | 820 ms | Pure swish, net snap + 2 short motion-trail ghosts | ~900 ms |
| 5 Logo / Buzzer | From half-court logo, shot clock at 0.0 | 90% (logo circle) | 50% | 980 ms | Swish + net whip + gold flash + 12–16 confetti bits + shot-clock "0.0" flash | ~1,060 ms; celebration tail to 1,400 ms |

Backspin: 1 rotation per 400 ms of flight (layup 1, logo ~2.5 rotations), `linear`.

Ball scale: from 1.0 at origin to 0.72 at rim for all tiers (farther shots start lower in the scene, so the size change reads as distance).

### Make details

- **Drop-in (tiers 1–3):** ball moves from rim center down 28 px through the net, 180 ms, `cubic-bezier(0.55, 0, 1, 0.45)` (gravity in), opacity 1 to 0 over the last 80 ms.
- **Net ripple:** net group `scaleY` 1 → 1.18 → 0.96 → 1, 320 ms, `cubic-bezier(0.34, 1.56, 0.64, 1)` (overshoot). Tier 4–5 swish uses 1.28 peak and 380 ms.
- **Swish (tiers 4–5):** ball never touches rim: no rim wobble. Net "whip": a 2 px skewX(-6deg) → 6deg → 0 on the net, 260 ms, `ease-out`.
- **Rim micro-hop (tier 2):** ball translateY -6 px and back, 90 ms each way, `ease-out` / `ease-in`.
- **Backboard kiss (tier 1):** backboard square flashes `--net-white` at 60% for 100 ms; ball reverses X by 6 px over 80 ms `ease-out`.
- **Tier 4 trail:** 2 ghost balls offset 40 ms and 80 ms behind, opacity 0.35 / 0.15. Remove after flight.
- **Tier 5 celebration:** scene background flashes `--spotlight` at 18% opacity, 0 → peak in 120 ms then fades out over 500 ms `ease-out`. Confetti: 12–16 small rects in tier colors, burst from rim, 900 ms, translate with `cubic-bezier(0.2, 0.8, 0.2, 1)` then gravity fall, rotate random. Shot-clock chip "0.0" pulses red-gold twice (2 × 180 ms).

### Miss animation (wrong answer = strike)

Any wrong answer uses a mid-range origin (30%) so misses look consistent and are never mistaken for a rare make.

| Phase | Motion | Duration | Easing |
|---|---|---|---|
| Flight | Same arc as tier 2, aimed 10 px long | 560 ms | rise/fall curves above |
| Rim hit | Ball contacts back rim; rim wobbles: rotate 0 → -5deg → 3deg → -1deg → 0 around its center | 280 ms | `cubic-bezier(0.36, 0.07, 0.19, 0.97)` |
| Bounce out | Ball pops up 36 px and out 50 px away from hoop, then falls off scene with 1 floor bounce (40% height of first) | 520 ms | up `cubic-bezier(0.25, 0.6, 0.45, 1)`, down `cubic-bezier(0.55, 0, 0.75, 0.4)` |
| Fade | Ball opacity 1 → 0 | 160 ms | `ease-in` |
| Strike | Strike indicator fires at rim-hit moment (see 7.3) | | |

Total ~1,000 ms to ball gone; strike feedback lands at ~560 ms.

"Already guessed" / invalid input does **not** shoot. It uses the input shake only (7.6), since it costs nothing.

### Input availability

The input clears and is re-enabled the moment the badge pops (tiers) or the strike lands (miss). If the player submits during an in-flight shot, queue it: the current shot jumps to its end state over 120 ms and the next shot starts.

## 7. UI Motion

All durations at 1x. Only `transform` and `opacity` are animated (exception: score counter text content).

### 7.1 Prompt card entrance (on load / new puzzle)

- Card: translateY 24 px → 0, opacity 0 → 1, scale 0.98 → 1. **420 ms**, `cubic-bezier(0.22, 1, 0.36, 1)` (ease-out-quint).
- Prompt text: follows 80 ms later, opacity 0 → 1, translateY 8 px → 0, 320 ms, same easing.
- Hoop/court scene: fades in 300 ms `ease-out`, starts at 0 ms (behind the card).
- Input field: 160 ms delay, opacity 0 → 1, 240 ms `ease-out`. Focus is set after the animation finishes (not before, to avoid keyboard pop mid-animation on mobile).
- Total until interactive: ~500 ms.

### 7.2 Answer chip + tier badge pop-in

- **Chip** (added to the top of the answers list): height reserved instantly (no layout jank), then translateY -8 px → 0, opacity 0 → 1, scale 0.9 → 1, **240 ms**, `cubic-bezier(0.34, 1.56, 0.64, 1)` (ease-out-back, small overshoot). Existing chips slide down via FLIP, 240 ms `cubic-bezier(0.22, 1, 0.36, 1)`.
- **Tier badge** (centered over the court scene, then flies into the chip):
  - Pop: scale 0.4 → 1.12 → 1, opacity 0 → 1, **320 ms**, `cubic-bezier(0.34, 1.56, 0.64, 1)`.
  - Hold: 500 ms (tier 1–3), 700 ms (tier 4), 900 ms (tier 5).
  - Fly to chip: translate to chip position, scale 1 → 0.45, **360 ms**, `cubic-bezier(0.65, 0, 0.35, 1)` (ease-in-out-cubic). The chip's badge slot fades in as it lands.
- Tier 4–5 badges add a shine sweep: a 30%-width linear-gradient highlight translating across the badge, 600 ms `ease-in-out`, once.
- Tier 5 badge: extra scale peak 1.2, and a gold ring pulse (scale 1 → 1.6, opacity 0.6 → 0, 600 ms `ease-out`).

### 7.3 Strike indicator

Three strike slots in the header (empty = outline circle in `--court-line`; filled = `--strike` X).

- Fill: X strokes draw on via `stroke-dashoffset` (100% → 0), 2 strokes staggered 60 ms, each **180 ms** `cubic-bezier(0.65, 0, 0.35, 1)`. Slot does scale 1 → 1.3 → 1, **260 ms**, `cubic-bezier(0.34, 1.56, 0.64, 1)`.
- Screen feedback: prompt card shake translateX 0, -8, 8, -5, 5, -2, 0 px, **360 ms**, `cubic-bezier(0.36, 0.07, 0.19, 0.97)`. Card border flashes `--strike` for 360 ms.
- Last strike remaining (2 of 3 used): the final empty slot gets a slow pulse, opacity 1 → 0.55 → 1, 1,600 ms `ease-in-out`, infinite, in `--warning`. Stop after 3 cycles to avoid nagging; resume on focus.
- Haptics (optional): `navigator.vibrate(40)` on strike, where supported and not reduced-motion.

### 7.4 Score counter roll-up

- Score counts from old to new value via `requestAnimationFrame`, `font-variant-numeric: tabular-nums` so width never shifts.
- Duration scales with tier: **400 ms** (tier 1), 500, 600, 750, **900 ms** (tier 5). Easing `cubic-bezier(0.16, 1, 0.3, 1)` (ease-out-expo) applied to the value.
- Counter scale bump 1 → 1.08 → 1 at the end, 200 ms `ease-out`. Points delta "+N" floats up 16 px and fades, 700 ms `ease-out`, in the tier color.
- Starts when the badge pops (not after it lands).

### 7.5 Results screen (puzzle over: all strikes used or player taps Finish)

Sequence, total ~2.2 s, skippable with a tap:

| Step | Element | Motion | Start | Duration | Easing |
|---|---|---|---|---|---|
| 1 | Court scene dims | opacity to 0.35 | 0 | 300 ms | `ease-out` |
| 2 | Results sheet | slide up from bottom, translateY 100% → 0 | 100 ms | 480 ms | `cubic-bezier(0.22, 1, 0.36, 1)` |
| 3 | "Final" scoreboard number | roll-up from 0 | 500 ms | 900 ms | `cubic-bezier(0.16, 1, 0.3, 1)` |
| 4 | Tier breakdown rows (5 rows: count per tier) | stagger fade + translateY 8 px → 0 | 700 ms, +70 ms each | 260 ms | `cubic-bezier(0.22, 1, 0.36, 1)` |
| 5 | Shareable emoji-free grid (tier-colored squares) | squares pop scale 0 → 1 | 1,100 ms, +40 ms each | 200 ms | `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| 6 | Best-shot highlight (rarest answer) | badge pop as in 7.2 | 1,500 ms | 320 ms | ease-out-back |
| 7 | Share / Come back tomorrow buttons | fade in | 1,800 ms | 240 ms | `ease-out` |

Countdown to next puzzle ticks once per second with no animation beyond the digit change.

### 7.6 Small interactions

| Interaction | Motion | Duration | Easing |
|---|---|---|---|
| Button press | scale 0.96 | 90 ms down / 140 ms up | `ease-out` |
| Input focus | ring 0 → 3 px `--ball-orange` (box-shadow; acceptable, tiny area) | 150 ms | `ease-out` |
| Duplicate / invalid answer | input shake translateX ±6 px, 3 cycles | 300 ms | `cubic-bezier(0.36, 0.07, 0.19, 0.97)` |
| Toast ("Already used") | translateY 12 px → 0, fade | 200 ms in, 160 ms out, 1,600 ms hold | `cubic-bezier(0.22, 1, 0.36, 1)` / `ease-in` |

## 8. Master Timing and Easing Table

| Animation | Duration | Easing |
|---|---|---|
| Gather squash | 80 ms | `ease-out` |
| Shot flight T1 / T2 / T3 / T4 / T5 | 420 / 560 / 700 / 820 / 980 ms | X `linear`; Y rise `cubic-bezier(0.25,0.6,0.45,1)`, fall `cubic-bezier(0.55,0,0.75,0.4)` |
| Ball backspin | 400 ms per rotation | `linear` |
| Drop-in through net | 180 ms | `cubic-bezier(0.55,0,1,0.45)` |
| Net ripple (make / swish) | 320 / 380 ms | `cubic-bezier(0.34,1.56,0.64,1)` |
| Tier 5 celebration | 1,400 ms tail | flash `ease-out`; confetti `cubic-bezier(0.2,0.8,0.2,1)` |
| Miss: rim wobble | 280 ms | `cubic-bezier(0.36,0.07,0.19,0.97)` |
| Miss: bounce out + fade | 520 + 160 ms | rise/fall curves; `ease-in` |
| Prompt card entrance | 420 ms | `cubic-bezier(0.22,1,0.36,1)` |
| Answer chip pop | 240 ms | `cubic-bezier(0.34,1.56,0.64,1)` |
| Tier badge pop / fly | 320 / 360 ms | `cubic-bezier(0.34,1.56,0.64,1)` / `cubic-bezier(0.65,0,0.35,1)` |
| Strike X draw + slot bump | 180 ms per stroke + 260 ms | `cubic-bezier(0.65,0,0.35,1)` / ease-out-back |
| Card shake on strike | 360 ms | `cubic-bezier(0.36,0.07,0.19,0.97)` |
| Score roll-up | 400–900 ms by tier | `cubic-bezier(0.16,1,0.3,1)` |
| Results sheet | 480 ms (sequence ~2.2 s) | `cubic-bezier(0.22,1,0.36,1)` |

Suggested CSS custom properties:

```css
:root {
  --ease-out-quint: cubic-bezier(0.22, 1, 0.36, 1);
  --ease-out-back: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out-cubic: cubic-bezier(0.65, 0, 0.35, 1);
  --ease-shake: cubic-bezier(0.36, 0.07, 0.19, 0.97);
  --ease-rise: cubic-bezier(0.25, 0.6, 0.45, 1);
  --ease-fall: cubic-bezier(0.55, 0, 0.75, 0.4);
}
```

## 9. prefers-reduced-motion Fallbacks

Detect with `@media (prefers-reduced-motion: reduce)` in CSS and `matchMedia('(prefers-reduced-motion: reduce)')` in JS (the WAAPI code branches on it). Also offer an in-game "Reduce motion" toggle that sets the same class, for users who don't know the OS setting.

Principle: keep the **information** (tier, strike, score), drop the **travel**. Replace movement with short opacity cross-fades (150–200 ms) or instant state changes.

| Animation | Reduced-motion behavior |
|---|---|
| Ball shot (all tiers) | No flight. Ball shown resting in the net (make) or on the floor beside the hoop (miss), fade in 150 ms. Tier origin indicated by a static marker dot on the court line (layup block, elbow, arc, deep, logo) that highlights for 600 ms. |
| Net ripple / rim wobble / backspin / trails | Removed. |
| Tier 5 celebration | No confetti, no full-scene flash. Gold badge with a static gold border; scene background tints to 8% spotlight, held 600 ms then fades 200 ms. |
| Prompt card entrance | Opacity 0 → 1, 200 ms, no translate/scale. |
| Chip pop | Opacity fade 150 ms; list reorder is instant (no FLIP slide). |
| Tier badge | Appears directly in the chip (no center pop, no fly), 150 ms fade. Shine sweep removed. |
| Strike | X appears instantly (no stroke draw, no bump); card border turns `--strike` for 600 ms instead of shaking. No vibration. Last-strike pulse replaced with a static `--warning` outline. |
| Score counter | Jumps to new value; "+N" shown statically next to it for 1,200 ms then fades 150 ms. |
| Results screen | Sheet fades in 200 ms; all rows present at once; no stagger, no roll-up. |
| Input shake (invalid) | Replaced with red border + toast. |
| Toasts | Fade only. |

Implementation note: do not rely on `animation-duration: 0.01ms !important` alone, because JS sequencing awaits `animation.finished`; the JS branch must call the end-state directly so the input never waits.

## 10. Accessibility and Performance Notes

- Every outcome is announced in an `aria-live="polite"` region: "Correct: Deep Three, plus 40 points" / "Strike 2 of 3". The SVG scene is `aria-hidden`.
- Tier meaning is carried by label text + icon + color (never color alone).
- Animate only `transform` / `opacity`; use `will-change: transform` on the ball only during flight, removed afterward.
- Target 60 fps on a mid-range 2020 Android phone; confetti capped at 16 elements.
- No animation ever blocks the input for more than 1,400 ms; queued submits fast-forward the current shot (120 ms).
- Keep total page art weight under 30 KB (inline SVG, no raster images).

## 11. Open Questions for the User

1. Should the strike count be 3? (Assumed 3 here; the indicator design adapts to any small number.)
2. Should wrong answers all use the same mid-range miss (current proposal), or should a miss "airball" option exist for something like a blank/joke answer?
3. Is haptic feedback on strike wanted?
4. Tier names: "Layup / Mid-Range / Three / Deep Three / Logo" are placeholders; confirm or rename.
