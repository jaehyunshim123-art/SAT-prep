# Ball Knowledge Daily: Rarity System

## 1. Tiers
Share `s` = players who gave this answer / players who gave any correct answer to this prompt (wrong answers don't count toward the total).

| Tier | Share s | Pts | Flavor | Emoji |
|---|---|---|---|---|
| 1 Layup | s ≥ 30% | 10 | "Everybody had that one." | ⚪ |
| 2 Mid-Range | 15% ≤ s < 30% | 25 | "Solid pull-up. Nothing fancy." | 🔵 |
| 3 Three | 5% ≤ s < 15% | 50 | "Splash. You know ball." | 🟣 |
| 4 Deep Three | 1% ≤ s < 5% | 75 | "From way downtown." | 🟠 |
| 5 Logo | s < 1% | 100 | "Pulled up from the logo. Bang." | 🔥 |

The emojis are placeholders. Swap them to match the tier colors that are already set.

## 2. Edge cases
- **Wrong answer (Brick):** 🧱. You lose 1 strike, score 0 points and stay on the same prompt.
- **Duplicate guess** (same player already used today, on any prompt): the guess is blocked before you submit. It's greyed out in autocomplete and the input shakes. No strike.
- **Answer nobody has given yet:** a valid answer is never left without a score. Smoothed share: `s = (n_a + k·seed_a) / (N + k)`

| Symbol | Type | Range | Meaning |
|---|---|---|---|
| n_a | int | 0+ | earlier players who gave this answer |
| N | int | 0+ | earlier correct answers to this prompt |
| seed_a | float | 0.005–1 | seeded estimate (0.5% if the answer has no seed) |
| k | int | 50 (tune 20–200) | weight given to the seed |
| s | float | 0–1 | share used to pick the tier |

Range: s always falls between seed_a and the real share. When N=0, s=seed_a. As N grows, s moves toward n_a/N. Because k>0, you can never divide by zero.
Example: seed 4%, n_a=0, N=200 → (0+2)/250 = 0.8% → Logo.
The tier is **locked when you submit** so the share line stays fixed. The next day, the results screen shows the final shares.

## 3. Daily structure
- **3 prompts.** Each one needs one correct answer.
- **3 strikes, shared across the whole day.** A third brick ends the day, and every unfinished prompt shows ⬛ and scores 0.
- **No reuse.** Each player can be used once per day. This adds strategy, since LeBron fits all three sample prompts.
- **Score** = sum of the 3 tiers, max 300. Strikes don't take points away. A strike only costs you a chance to keep going.
- **Share line** (bricks come first, then the result for each prompt):

```
Ball Knowledge Daily #42 🏀 175/300
🧱🟣 · 🔥 · ⚪
```

## 4. Day-one seeds
The designer writes seed_a for every expected answer (they add up to about 100%). Valid answers without a seed get 0.5%. The k=50 blend applies the seeds on day one and lets real data replace them within about 100–200 players.

## 5. Sample prompts (career and award facts as of the 2025–26 season)

**A. Name a player with 30,000+ career NBA regular-season points**
- LeBron James — 30% (Layup)
- Michael Jordan — 24% (Mid-Range)
- Kobe Bryant — 18% (Mid-Range)
- Kareem Abdul-Jabbar — 10% (Three)
- Kevin Durant — 7% (Three)
- Karl Malone — 5% (Three)
- Dirk Nowitzki — 4% (Deep Three)
- Wilt Chamberlain — 2% (Deep Three)

**B. Name a player with 3+ NBA MVP awards**
- Michael Jordan — 26% (Mid-Range)
- LeBron James — 24% (Mid-Range)
- Nikola Jokić — 14% (Three)
- Kareem Abdul-Jabbar — 9% (Three)
- Magic Johnson — 8% (Three)
- Larry Bird — 8% (Three)
- Wilt Chamberlain — 5% (Three)
- Bill Russell — 4% (Deep Three)
- Moses Malone — 2% (Deep Three)

**C. Name a #1 overall NBA draft pick from 2003–2014**
- LeBron James — 22% (Mid-Range)
- Anthony Davis — 14% (Three)
- Kyrie Irving — 13% (Three)
- Derrick Rose — 11% (Three)
- Andrew Wiggins — 8% (Three)
- Blake Griffin — 8% (Three)
- John Wall — 7% (Three)
- Dwight Howard — 6% (Three)
- Greg Oden — 4% (Deep Three)
- Anthony Bennett — 3% (Deep Three)
- Andrea Bargnani — 2.5% (Deep Three)
- Andrew Bogut — 1.5% (Deep Three)

Logo results are left to real data on purpose. Don't seed any expected answer below 1%.
