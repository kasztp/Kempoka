# Character creation stat balance — design

## Context

Create Fighter ([index.html](../../../index.html), [game-logic.js](../../../game-logic.js))
currently exposes 6 independent range sliders — `maxHp`, `speed`, `power`, `defense`,
`build.scale` (height), `build.girth` — each clamped to its own min/max in
`normalizeCharacter()`, with no relationship between them. A player can drag every
slider to its maximum simultaneously and produce a fighter with no drawbacks: max HP,
max speed, max power, max defense, and (since `build` has zero effect on combat stats)
any size they like.

Investigation into the existing move/combat code confirmed two relevant facts:

- **Reach is a fixed constant per move** (`m.reach`, e.g. Jab=52, Roundhouse=86,
  [index.html:369-370](../../../index.html)), untouched by `build.scale`/`girth`. A bigger
  character does not hit farther.
- **Build only affects hurtbox size.** `bodyRect()` ([game-logic.js:280](../../../game-logic.js))
  scales height with the fighter's own `scale` and width with `scale*girth` — bigger
  build is a pure combat handicap (bigger target, no offsetting reach bonus) under the
  current rules.

This spec adds a **point-budget system**: every stat costs points from a shared pool,
build size grants or costs bonus budget (since it's an existing handicap/advantage on
its own), and the Create Fighter UI enforces the budget live so no combination of
sliders can produce an over-budget fighter. It also rebalances the built-in roster
where needed to keep them budget-legal, with one deliberate, named exception for Sensei
Rob.

This spec does **not** cover: changing `normalizeCharacter()`'s existing per-field
clamps (unchanged), retroactively re-validating already-saved custom fighters
(pre-existing localStorage/shared-roster fighters keep working as saved — see
Non-goals), or changing reach/hitbox mechanics themselves.

## Goals

- A player cannot create a maxed-out-everywhere fighter — stats trade off against a
  shared budget.
- Build size participates in the trade-off: a bigger fighter (already an easier target)
  gets bonus budget to spend on stats; a smaller fighter (already a smaller target)
  costs some of that budget.
- The Create Fighter screen shows the budget live and hard-caps sliders at the max
  affordable value — no way to save an over-budget fighter through the UI.
- The 🎲 Randomize button always produces a budget-legal fighter.
- A concise, translated hint near the Height/Girth sliders tells players the hurtbox
  trade-off exists (e.g. "Bigger = easier to hit").
- The 5 built-in characters are checked against the same formula; any that would be
  illegal under it get rebalanced to fit — except Sensei Rob, who is allowed a small,
  documented, intentional overage (faster than the rest of the roster, tougher than his
  near-average build would otherwise justify).

## Non-goals

- No retroactive budget enforcement in `normalizeCharacter()`. It keeps its existing
  per-field min/max clamps only. A custom fighter saved before this feature (or an
  over-budget one loaded from the shared roster) keeps working exactly as saved; editing
  it further in Create Fighter is gated by the live budget going forward.
- No change to reach, hitbox mechanics, or move data.
- No new dependencies, no build step — same dual-load (`<script>` + `require()`) pattern
  as the rest of `game-logic.js`.

## Cost formula

Each of the 4 combat stats costs points on a 0–10 scale, linearly normalized across its
existing min–max range (unchanged from today):

```js
cost(v, min, max) = 10 * (v - min) / (max - min)
```

| Stat | min | max |
|---|---|---|
| maxHp | 80 | 140 |
| speed | 0.8 | 1.35 |
| power | 0.8 | 1.4 |
| defense | 0.8 | 1.2 |

Build does not cost points directly — it shifts the available budget, since a bigger
body is already a handicap (bigger hurtbox, no reach bonus) and a smaller body is
already an advantage (smaller hurtbox) under the existing combat math:

```js
buildBonus(scale, girth) = 16*(girth - 1.0) + 16*(scale - 1.0)
```

Total cost must not exceed the budget:

```
cost(maxHp) + cost(speed) + cost(power) + cost(defense) - buildBonus(scale, girth)  ≤  BUDGET
```

`BUDGET = 25`.

These constants (`BUDGET`, the two `16` build-bonus weights, and the per-stat 0–10
scale) live as named constants in `game-logic.js` alongside the existing stat
min/max values, not hardcoded inline, so they stay a single source of truth the UI and
any future test can reference.

Impact sanity check (why a linear range-normalized cost is reasonable despite looking
uneven at a glance): across their full range, speed changes move-speed by 1.69×,
power changes damage dealt by 1.75× (`computeDamage`'s `power` factor), and defense
changes damage taken by 1.5× (`computeDamage`'s `1/defense` factor) — comparable orders
of magnitude, so no stat is secretly worth much more or less than another end-to-end.

## Built-in roster check

Running the formula against the current 5 built-ins:

| Character | HP cost | Speed cost | Power cost | Defense cost | Build bonus | **Net cost** | Legal @ 25? |
|---|---|---|---|---|---|---|---|
| Zsolti | 8.7 | 0.4 | 8.3 | 9.5 | +10.4 | 16.5 | yes |
| Endre | 2.0 | 7.3 | 9.7 | 1.0 | −3.5 | 23.5 | yes (tightest) |
| Imi | 4.3 | 4.5 | 3.3 | 5.0 | +0.3 | 16.9 | yes |
| Dori | 2.7 | 9.5 | 1.0 | 4.0 | −2.6 | 19.7 | yes |
| Rob (current) | 5.0 | 4.5 | 4.2 | 7.0 | +0.3 | 20.4 | yes |

All 4 non-Rob built-ins are already legal under a 25-point budget — **no stat changes
needed for Zsolti, Endre, Imi, or Dori.** This is a deliberate outcome, not a
coincidence: the budget number (25) was picked so the existing cast (minus Rob's
upcoming exception) defines the ceiling, keeping the diff minimal.

### Sensei Rob's exception

Rob's build (`scale:1.02, girth:1.0`) is near-average, earning almost no build bonus
(+0.3) — so a budget-legal Rob couldn't be both the fastest and one of the toughest
characters at once. Per the request, he gets a deliberate, documented overage instead of
a code-level bypass (budget enforcement is UI-only, so a hand-authored built-in
character is already free to exceed it — no special-casing required):

| Stat | Before | After |
|---|---|---|
| speed | 1.05 | **1.33** (edges past Dori's 1.32, the current fastest) |
| defense | 1.08 | **1.15** (2nd-highest in the roster, unusual for his near-average build) |
| power, maxHp, build | unchanged | unchanged |

New net cost: **27.23** — 2.23 over the 25-point budget. This will be marked with a code
comment on Rob's `CHARACTERS` entry explaining it's an intentional sensei/final-boss
exception, not an oversight, so it doesn't get "fixed" by a future balance pass.

## Create Fighter UI changes

- **Budget bar**: a new line near the stat sliders, e.g. `STAT BUDGET: 12 / 25
  remaining`, recomputed on every slider change from the live `draft` values.
- **Hard-capped sliders**: each stat slider's effective max is derived live from the
  other 3 stats' current cost plus the current build bonus — dragging past the
  remaining budget clamps at the maximum affordable value for that stat (inverting the
  linear cost formula per-stat; no iterative solving needed, since cost is linear in
  each variable). Build sliders (Height/Girth) are not themselves budget-capped — they
  only change how much budget is available for the 4 stats — but per their own existing
  min/max range.
- **Randomize (🎲)**: rolls stats and build as today, then — if the roll lands over
  budget — scales the 4 stat rolls down proportionally (not re-rolling) so every
  randomized fighter is guaranteed legal.
- **Reducing build after maxing stats**: since a smaller build lowers the available
  budget, dragging Height/Girth down after the 4 stats are already at their current
  budget ceiling can leave the draft over its new (lower) budget. On any build-slider
  change, re-check the total; if now over budget, apply the same proportional
  scale-down used by Randomize to the 4 stats so the draft is never left in an illegal
  state, in either direction.
- **Hittability hint**: one new, translated I18N string near the Height/Girth sliders,
  concise per the existing Controls-page tone, e.g. English: *"Bigger = easier to
  hit"*. Added to `I18N` in `game-logic.js` alongside the existing `heightStat`/
  `girthStat` keys, translated to all 6 supported languages (`en/de/es/it/fr/hu`) like
  every other UI string — the project's existing i18n completeness test
  (`npm test`) already fails if any language is missing a key, so this is
  self-enforcing.

## Testing

- `game-logic.test.js` gets new unit tests for the cost formula: each of the 5 built-in
  characters' net cost matches the table above (including Rob's intentional 27.23
  overage), and a couple of boundary cases (min/max stat values, min/max build values)
  produce sane costs.
- No new WebGL/visual testing is needed — this is pure data/logic plus a 2D UI element,
  not a rendering change.
- Manual verification in-browser: confirm the budget bar updates live, sliders clamp
  correctly at 0 remaining budget, Randomize never produces an illegal fighter across
  several rolls, and the hittability hint renders (and shrinks-to-fit, per the existing
  `fitText` convention) in at least English and one other language.
