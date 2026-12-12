# Ball Knowledge Daily — UX: Screen Flow, Input & Controls

Status: DRAFT for approval. Scope: layout/scroll/focus ("camera"), input, controls, accessibility.
Not in scope: visual style (art-director), scoring/rarity math (game-designer), implementation (ui-programmer).

Open questions are marked **[Q]**: they need a decision from the creative director.

---

## 1. Screen flow

One HTML page, no route changes. Each "screen" is a state of one `<main>` region, so the browser back
button never loses progress. State (answers, strikes, current prompt) is saved to `localStorage` after
every submit, so a reload or app switch resumes exactly where the player was.

```
Landing ──Play──> Prompt N ──submit──> Answer reveal ──Next──> Prompt N+1 ... ──> Results/Share
   ^                                                                                  |
   └───────────────────── (returning same day: Landing shows "See results") <─────────┘
```

### 1.1 Landing
Visible:
- Title, puzzle number and date ("#142 · Dec 12").
- One-line rules: "Name a player for each prompt. Rarer answers score higher. 3 wrong answers and you're out." **[Q] strike count and whether strikes are per-prompt or per-day.**
- Primary button: **Play** (or **Continue** if a run is in progress, **See results** if done today).
- Secondary: "How to play" (expands inline, not a modal), settings (gear).
- Countdown to next puzzle only after today is finished.

Purpose for the player: know what today is, what the rules are, and start in one tap.

### 1.2 Prompt
Layout from top to bottom (mobile):
1. Compact header bar (single line, ≤ 48px): progress "Prompt 2 of 5", strike pips, settings.
2. Prompt text, large ("Name a player with 30,000+ career points").
3. Answer field with suggestion list directly below it.
4. **Submit** button, full width, right under the field.

Nothing else. No ads, no previous answers here (they are on the results screen). The player should see
the prompt, the field and the strike count at the same time with the keyboard open (see §3.1).

### 1.3 Answer reveal
Replaces the input area in place (prompt stays visible on top, so the player sees the question and the
answer together):
- The answer as recorded: "Dirk Nowitzki".
- Tier, shown with **name + icon + color + rank**: e.g. "Deep Cut — tier 4 of 5", plus percentage
  "4% of players said this". **[Q] whether % is shown live or only after the day ends.**
- For a wrong answer: "Not a match — strike 2 of 3", and the reason when known ("Dwyane Wade: 23,165 pts").
- Primary button: **Next prompt** (or **See results** after the last prompt). Gets focus automatically.
- **[Q] One answer per prompt, or keep answering until a correct answer?** This spec assumes: a wrong answer costs a strike and the player may try again on the same prompt; a correct answer ends the prompt.

No auto-advance timer: the player reads at their own pace (a hard rule for screen reader and low-vision users).

### 1.4 Results / Share
- Score summary and tier per prompt, listed as text rows: "1. LeBron James — Common (tier 1)".
- The emoji line preview exactly as it will be shared, e.g. `Ball Knowledge #142 🟦🟪🟨❌🟧`.
- Primary button: **Share** (uses `navigator.share` on mobile, falls back to copy-to-clipboard with a
  "Copied" toast that is also announced to screen readers).
- Secondary: "Copy text", "See what others said" (if rarity data is public after the day).
- Countdown to next puzzle.

---

## 2. Input

### 2.1 The field
- `<input type="text">` with `role="combobox"`, `aria-autocomplete="list"`, `aria-expanded`,
  `aria-controls` → listbox, `aria-activedescendant` → highlighted option.
- Attributes: `autocomplete="off" autocorrect="off" autocapitalize="words" spellcheck="false"
  enterkeyhint="go" inputmode="text"`. Font size ≥ 16px (prevents iOS zoom on focus).
- Visible label (the prompt is the label via `aria-labelledby`), placeholder "Type a player name".
- Clear (×) button inside the field once text is present, 44×44 hit area.

### 2.2 Autocomplete
- Starts after **2 characters** (1 character returns too many names to be useful).
- Shows up to **5 suggestions on mobile, 8 on desktop**. Five fits above a phone keyboard; more
  forces scrolling inside a list that is already squeezed.
- Each row: full name + a disambiguator in smaller text (years active, e.g. "Anthony Davis · 2012–").
  Disambiguator is required: there are many shared names (two Gerald Hendersons, Patrick Ewing Sr./Jr.).
- Matching, in rank order:
  1. Prefix match on first or last name ("jok" → Nikola Jokić; "jam" → LeBron James, James Harden).
  2. Prefix match on a known nickname/alias, shown as "The Mailman → Karl Malone".
  3. Substring match anywhere in the name.
  4. Fuzzy (edit distance ≤ 1 for 4–6 chars, ≤ 2 for 7+), so "Giannis Antetokoumpo" still finds him.
  Ties broken by a popularity weight so famous players come first.
- Accent/diacritic-insensitive: compare on a normalized form (`NFD`, strip combining marks, lowercase,
  also strip `.`, `'`, `-`): "jokic" = "Jokić", "oneal" = "O'Neal", "pj tucker" = "P.J. Tucker".
  Always *display* the proper spelling with accents.
- Matching text in each suggestion is bolded (not color only).
- Nicknames: a curated alias table (e.g. "King James", "Dirk", "Shaq", "CP3", "The Greek Freak").
  Alias matches show the alias and the real name so the player confirms who they are picking.
- **Does not reveal answers.** The list contains every player in the database, not only valid answers
  for this prompt, and the order must not depend on validity. Otherwise autocomplete becomes a cheat.
- No match: show "No player found — check spelling" as a non-selectable row. Submit is disabled.

### 2.3 Only known players can be submitted (typo protection)
- A submission is always a **player ID**, never raw text. Typos can never cost a strike.
- Submit is enabled only when the field contains a selected player (selection fills the field with the
  canonical name and stores the ID). Editing the text after selecting clears the selection.
- Enter with the list open and nothing highlighted: if exactly one suggestion exists, or the typed text
  exactly matches one name (normalized), select it. Otherwise highlight the first suggestion and do
  **not** submit — a second Enter confirms. This stops accidental submits of the top guess.
- Two-step for wrong answers? No: the selection step is the confirmation. Adding a "are you sure" dialog
  every time would slow everyone down to save a few people.

### 2.4 Duplicates
- Same player already given for **this prompt** (e.g. after a wrong attempt, or if multi-answer):
  the suggestion row shows "Already guessed" and is not selectable. No strike.
- Same player used on a **different prompt**: allowed by default. **[Q] Should one player be usable on
  only one prompt per day?** If yes, mark those rows "Used on prompt 1" and make them unselectable.
- Double-tap / double-Enter: Submit disables on the first press until the reveal shows (prevents
  double submit on slow networks).

### 2.5 Network
- If grading needs the server: show a spinner inside the Submit button, keep the field visible, and on
  failure keep the answer and show "Couldn't send — Retry". A network error never costs a strike.
- Player list (name, aliases, years, ID) loads once at start; ~5,000 players compresses to well under
  200 KB, so autocomplete works offline and instantly.

---

## 3. Controls: mobile vs desktop

### 3.1 On-screen keyboard and the "camera"
- When the field gets focus, the layout must keep **prompt + field + suggestions + Submit** above the
  keyboard. Use `visualViewport` resize events to size the content area to the visible height, and pin
  the header. Use `interactive-widget=resizes-content` in the viewport meta where supported.
- Suggestions open **below** the field, between the field and Submit; with only 5 rows this fits on a
  360×640 phone with the keyboard open. If the visible height is under ~320px, reduce to 3 suggestions.
- The prompt text may scroll up and shrink to 2 lines with an ellipsis + "show" toggle when the keyboard
  is open, but must stay readable.
- No page-level scroll jumps: the field never moves while typing. Do not call `scrollIntoView` on
  every keystroke; call it once on focus.
- Do not auto-focus the field on page load on mobile (the keyboard would pop over the rules). Do
  auto-focus it after the player taps Play or Next prompt, since they clearly want to type.

### 3.2 Thumb reach and tap targets
- All tap targets ≥ 44×44 CSS px, with ≥ 8px between them. Suggestion rows ≥ 48px tall.
- Primary buttons (Play, Submit, Next, Share) are full width and in the lower half of the screen, the
  natural thumb zone. Settings/help go top-right (rarely used, fine to be harder to reach).
- Tapping a suggestion selects it but does not submit (avoids mis-taps costing strikes). **[Q]
  Alternative: tap = select + submit, faster but riskier. Recommended: tap selects only.**

### 3.3 Desktop keyboard shortcuts
| Key | Action |
|---|---|
| Typing anywhere on prompt screen | focuses the field and inserts the character |
| ↓ / ↑ | move highlight in suggestions (wraps) |
| Enter | select highlighted suggestion; Enter again submits (see §2.3) |
| Tab | accepts highlighted suggestion, then moves to Submit |
| Esc | close suggestions; second Esc clears field |
| Enter / Space on reveal | Next prompt (button has focus) |
| `?` (when field not focused) | open How to play |

No single-letter shortcuts while the field has focus (they would steal typing). Mouse: hover highlights,
click selects.

---

## 4. Accessibility

### 4.1 Focus order
Landing: Play → How to play → Settings.
Prompt: field → suggestion list (via arrows, not Tab) → Clear → Submit → header controls.
Reveal: focus moves to **Next prompt**; the result text is announced (below), not focused.
Results: focus moves to the results heading, then Share → Copy → Other.
Focus is never lost to `<body>` when a screen changes; each change sets focus explicitly. Focus
outline always visible (≥ 3:1 contrast, 2px).

### 4.2 Screen reader announcements
One polite live region (`aria-live="polite"`, visually hidden) for:
- Suggestion count: "5 suggestions available" (debounced 500ms after typing stops, not per key).
- Reveal: "Correct. Dirk Nowitzki. Tier 4 of 5, Deep Cut. 4 percent of players chose this."
- Wrong: "Not a match. Dwyane Wade. Strike 2 of 3. 1 strike left."
- Copy: "Result copied to clipboard."
One assertive message only for the final strike: "Out of strikes. Showing results."
Screen change: each screen has an `<h1>`/`<h2>` and `document.title` updates ("Prompt 2 of 5 — Ball
Knowledge Daily").

### 4.3 Tier not by color alone
Each tier has: a **name** (e.g. Common / Solid / Sharp / Deep Cut / Ball Knowledge — names are a
placeholder **[Q]**), a **number** ("tier 4 of 5"), a **distinct icon shape**, and a color. Tier colors
must be distinguishable in deuteranopia/protanopia/tritanopia simulation; a high-contrast palette option
in settings. Strikes use ❌ shape + "Strike 2 of 3" text, not just red.

### 4.4 Share line
The emoji line is decorative for screen readers on the page: wrap with `aria-hidden` and provide the
text version beside it ("Prompt 1: tier 1. Prompt 2: tier 3..."). **[Q]** offer "plain text share" toggle
(e.g. "1-3-5-X-4") for people sharing to screen reader users.

### 4.5 Checklist
- [x] Keyboard only: full flow via Tab/Enter/arrows.
- [x] Gamepad: not applicable (web, no gamepad support planned).
- [x] Text: base 16px, prompt ≥ 22px, respects browser zoom to 200% without horizontal scroll.
- [x] Not color alone: tier name + number + icon.
- [x] No flashing: reveal animation is a ≤ 300ms fade/scale; respects `prefers-reduced-motion` (no
      confetti/shake when set).
- [x] Subtitles: no spoken audio. Any sound effects are optional, off by default **[Q]**, and never the
      only signal.
- [x] Scales 320px–1440px wide; desktop centers a ≤ 560px column.

---

## 5. Open questions summary
1. Strike count, and per-prompt or per-day.
2. Wrong answer: retry on same prompt, or prompt ends?
3. Can the same player be used on several prompts in one day?
4. Show rarity % live or only after the day ends (live % depends on early players)?
5. Tap suggestion = select only (recommended) or select + submit?
6. Tier names.
7. Sound on/off default.
