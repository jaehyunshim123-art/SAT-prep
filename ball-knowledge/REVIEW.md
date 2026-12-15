# Ball Knowledge review (15 Dec 2026)

Notes for whoever picks this branch up next in Claude Code. I played full Knockout games (win and loss) and opened the Daily Dunk in headless Chrome at phone (420px) and desktop (1300px) sizes, with reduced motion on and off. There were no console errors.

## Fixed in this commit

1. **Reduced motion / FX OFF hid the UI (the biggest bug).** `.reduce *` and the `prefers-reduced-motion` rule set `animation-play-state:paused`, which froze every animation on its first frame. That left the Knockout prompt panel stuck at 20% opacity (from `kopulse`) and left anything using `.pop`, `.up` or `eban` invisible. This hit everyone who taps FX: OFF, and every phone with Reduce Motion turned on. Now animations jump to their end state (1ms duration, 1 iteration). The OS media query is gone because the `reduce` flag already defaults to the OS setting and adds `.reduce` on load, so the FX button now really overrides the OS setting.
2. **You couldn't see the shot clock on phones during your Knockout turn.** Focusing the input scrolls the scoreboard clock off-screen. In the stacked layout there's now a `#koMini` line in the panel ("SHOT CLOCK · 8") that blinks red at 3 seconds or less.
3. **Coins for passing.** Tapping PASS straight away paid +5 coins for every ~30-second game. Now you need at least one correct answer to earn placement coins (unless you win), and the end screen says so.
4. **The AI could say "undefined".** `aiPlan` picked a wrong answer from an empty list when a prompt had no non-answers in its pool. It now falls through to the shot clock instead. I checked all 16 `KO_BANK` prompts: every answer can be picked from autocomplete, and each prompt has wrong options, so this was a latent bug.

## Still to look at (not changed)

- **Home HUD on phones:** the SOUND button wraps onto a second row under STREAK/DUNK/coins/FX.
- **Daily Dunk on phones:** the prompt panel covers the hoop and half of the scoreboard clock.
- **Docs are out of date:** `design/rarity-tiers.md` describes 3 prompts and 3 strikes, but the build runs 7 prompts per round.
- **Knockout autocomplete** doesn't grey out names that have already been said, so you lose a life for "ALREADY SAID". That's fine if remembering is part of the game; otherwise grey them out the way the Daily does.
- **Size:** `index.html` is about 235 KB in one file, so think about splitting data (players, prompts, eggs) into separate JS files before it grows more.
