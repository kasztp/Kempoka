# Character Creation Stat Balance Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a point-budget system to Create Fighter so stats/build trade off against each other, and rebalance the built-in roster (Sensei Rob excepted) to fit it.

**Architecture:** Pure cost-formula functions live in `game-logic.js` (DOM-free, dual-loadable, unit-testable) alongside the existing stat-range constants they replace. `index.html`'s Create Fighter screen calls those functions every frame to clamp sliders live and to keep 🎲 Randomize legal. No new files, no new dependencies.

**Tech Stack:** Vanilla JS, `node --test` (existing project conventions — see `CLAUDE.md`).

## Global Constraints

- No build step, no new dependencies — same dual-load (`<script>` + `require()`) pattern as the rest of `game-logic.js` ([CLAUDE.md](../../../CLAUDE.md)).
- `normalizeCharacter()`'s existing per-field min/max clamps stay unchanged — the budget is enforced **only** in the Create Fighter UI, never retroactively (spec Non-goals).
- New `I18N` keys must be translated to all 6 supported languages (`en/de/es/it/fr/hu`) — the existing completeness test in `game-logic.test.js` fails automatically if one is missing, no new test needed for that.
- Budget formula: `cost(v,min,max) = 10*(v-min)/(max-min)` per stat; `buildBonus(build) = 16*(build.girth-1.0) + 16*(build.scale-1.0)`; legal iff `cost(hp)+cost(speed)+cost(power)+cost(defense) - buildBonus(build) <= 25`.
- Do not push to GitHub — commit locally only (per user instruction this session).

---

### Task 1: Stat-range constants + budget cost formula in `game-logic.js`

**Files:**
- Modify: `game-logic.js:74-104` (introduce `STAT_RANGES`/`BUILD_RANGES` constants, reuse them in `normalizeCharacter`'s clamps)
- Modify: `game-logic.js:469-476` (export new symbols)
- Test: `game-logic.test.js`

**Interfaces:**
- Produces (used by Task 3 and by `index.html` in Tasks 4-5):
  - `STAT_RANGES` — `{ maxHp:[80,140], speed:[0.8,1.35], power:[0.8,1.4], defense:[0.8,1.2] }`
  - `BUILD_RANGES` — `{ scale:[0.8,1.25], girth:[0.75,1.5] }`
  - `STAT_BUDGET` — `25`
  - `BUILD_BONUS_WEIGHT` — `16`
  - `statCost(value, range)` → `number`
  - `buildBonus(build)` → `number` (`build` = `{scale, girth}`)
  - `totalStatCost(stats)` → `number` (sum of `statCost` over the 4 `STAT_RANGES` keys)
  - `statBudgetNet(stats, build)` → `number` (`totalStatCost(stats) - buildBonus(build)`; legal iff `<= STAT_BUDGET`)
  - `maxAffordableStat(key, stats, build)` → `number` (max legal value for `stats[key]` holding the other 3 stats + build fixed)
  - `rescaleStatsToBudget(stats, build)` → `{maxHp,speed,power,defense}` (new object; unchanged values if already legal, else every stat's cost scaled down by the same factor so the total lands exactly at budget)

- [ ] **Step 1: Write the failing tests**

Add to `game-logic.test.js`, after the existing `require(...)` destructure add the new names to the import list:

```js
const {
  KYU_RANKS, DAN_RANKS, BELT_TABLE, getBelt, giAboveBlue, BELT_CHOICES, beltLabel,
  CHARACTERS, CharacterStore, SharedStore,
  HAIR_ORDER, BEARD_ORDER, GLASSES_ORDER, TINT_ORDER, SPECIAL_TYPE_IDS, normalizeCharacter,
  MOVES, PUNCHES, KICKS, CLINCH_RANGE,
  computeDamage, fh, bodyRect, rectsOverlap, inClinchRange, faceDir, moveDir,
  SUPPORTED_LANGS, I18N, t, detectDefaultLang,
  STAT_RANGES, BUILD_RANGES, STAT_BUDGET, BUILD_BONUS_WEIGHT,
  statCost, buildBonus, totalStatCost, statBudgetNet, maxAffordableStat, rescaleStatsToBudget,
} = require('./game-logic.js');
```

Then add a new test section at the end of the file:

```js
// ---------- stat budget (Create Fighter balance) --------------------------------
test('statCost: 0 at the floor, 10 at the ceiling, linear between', () => {
  assert.equal(statCost(80, STAT_RANGES.maxHp), 0);
  assert.equal(statCost(140, STAT_RANGES.maxHp), 10);
  assert.equal(statCost(110, STAT_RANGES.maxHp), 5);
});
test('buildBonus: zero at baseline (1.0/1.0), positive above, negative below', () => {
  assert.equal(buildBonus({scale:1.0, girth:1.0}), 0);
  assert.ok(buildBonus({scale:1.2, girth:1.45}) > 0);
  assert.ok(buildBonus({scale:0.86, girth:0.92}) < 0);
});
test('statBudgetNet: matches hand-computed net cost for each built-in stat/build combo', () => {
  const cases = [
    [{maxHp:132,speed:0.82,power:1.3,defense:1.18}, {scale:1.2,girth:1.45}, 16.4636],
    [{maxHp:92,speed:1.2,power:1.38,defense:0.84}, {scale:0.86,girth:0.92}, 23.4594],
    [{maxHp:106,speed:1.05,power:1.0,defense:1.0}, {scale:1.0,girth:1.02}, 16.8921],
    [{maxHp:96,speed:1.32,power:0.86,defense:0.96}, {scale:0.94,girth:0.9}, 19.6812],
  ];
  for(const [stats, build, expected] of cases){
    assert.ok(Math.abs(statBudgetNet(stats, build) - expected) < 0.01,
      `expected ~${expected}, got ${statBudgetNet(stats, build)}`);
  }
});
test('maxAffordableStat: caps a stat at exactly the budget when the other 3 are fixed', () => {
  const stats = {maxHp:100, speed:1.0, power:1.0, defense:1.0}; // cost 3.33+3.64+3.33+5=15.3
  const build = {scale:1.0, girth:1.0}; // buildBonus 0
  const maxHp = maxAffordableStat('maxHp', stats, build);
  const projected = { ...stats, maxHp };
  assert.ok(Math.abs(statBudgetNet(projected, build) - STAT_BUDGET) < 0.01,
    `raising maxHp to its cap should land net cost at budget, got ${statBudgetNet(projected, build)}`);
});
test('rescaleStatsToBudget: no-op when already legal', () => {
  const stats = {maxHp:100, speed:1.0, power:1.0, defense:1.0};
  const build = {scale:1.0, girth:1.0};
  assert.deepEqual(rescaleStatsToBudget(stats, build), stats);
});
test('rescaleStatsToBudget: scales an over-budget roll down to exactly the budget', () => {
  const stats = {maxHp:140, speed:1.35, power:1.4, defense:1.2}; // maxed out, cost 40
  const build = {scale:1.0, girth:1.0}; // buildBonus 0
  const scaled = rescaleStatsToBudget(stats, build);
  assert.ok(Math.abs(statBudgetNet(scaled, build) - STAT_BUDGET) < 0.01,
    `expected net cost ~${STAT_BUDGET}, got ${statBudgetNet(scaled, build)}`);
  for(const k of ['maxHp','speed','power','defense']) assert.ok(scaled[k] < stats[k], `${k} should have been scaled down`);
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `node --test game-logic.test.js`
Expected: FAIL — `STAT_RANGES`/`statCost`/etc. are `undefined` (not exported yet).

- [ ] **Step 3: Implement the constants and functions**

Replace the inline min/max literals in `normalizeCharacter` with the new shared constants, and add the cost-formula functions. In `game-logic.js`, replace lines 78-104 (the block from `// ---------- Character validation ...` through the closing of the `stats:` block inside `normalizeCharacter`) with:

```js
// ---------- Character validation -----------------------------------------------
// ponytail: the trust boundary for any character NOT authored by this codebase's own
// Create screen — persisted localStorage records today, a shared/cloud roster next.
// Clamps every stat to the same min/max the Create-form sliders enforce (index.html's
// cfHp/cfSpeed/... inputs), enforces every enum, and caps name lengths (matching the
// inputs' maxlength). Returns null for anything too broken to salvage (no id/name).
const STAT_RANGES = { maxHp:[80,140], speed:[0.8,1.35], power:[0.8,1.4], defense:[0.8,1.2] };
const BUILD_RANGES = { scale:[0.8,1.25], girth:[0.75,1.5] };
// ---------- Stat budget (Create Fighter balance) --------------------------------
// ponytail: single source of truth for the point-budget system. Build isn't itself
// costed — a bigger body is already a handicap (bigger hurtbox, no reach bonus, see
// bodyRect() below) so it *grants* bonus budget instead; a smaller body costs some.
// See docs/superpowers/specs/2026-07-27-character-creation-balance-design.md.
const STAT_BUDGET = 25;
const BUILD_BONUS_WEIGHT = 16;
function statCost(value, range){ return 10 * (value - range[0]) / (range[1] - range[0]); }
function buildBonus(build){ return BUILD_BONUS_WEIGHT*(build.girth-1.0) + BUILD_BONUS_WEIGHT*(build.scale-1.0); }
function totalStatCost(stats){
  return statCost(stats.maxHp,STAT_RANGES.maxHp) + statCost(stats.speed,STAT_RANGES.speed)
       + statCost(stats.power,STAT_RANGES.power) + statCost(stats.defense,STAT_RANGES.defense);
}
function statBudgetNet(stats, build){ return totalStatCost(stats) - buildBonus(build); }
// Max legal value for stats[key], holding the other 3 stats + build fixed — used to
// hard-cap the slider the player is actively dragging.
function maxAffordableStat(key, stats, build){
  const range = STAT_RANGES[key];
  const otherCost = totalStatCost(stats) - statCost(stats[key], range);
  const allowed = STAT_BUDGET + buildBonus(build) - otherCost;
  const value = range[0] + (range[1]-range[0]) * (allowed/10);
  return Math.min(range[1], Math.max(range[0], value));
}
// Scales all 4 stats down by the same factor so total cost lands exactly at budget —
// used by Randomize and when shrinking build leaves the draft over its new (lower)
// budget. No-op (returns stats unchanged) when already legal.
function rescaleStatsToBudget(stats, build){
  const net = statBudgetNet(stats, build);
  if(net <= STAT_BUDGET) return stats;
  const available = STAT_BUDGET + buildBonus(build);
  const factor = available / totalStatCost(stats);
  const scaled = {};
  for(const key of Object.keys(STAT_RANGES)){
    const range = STAT_RANGES[key];
    const newCost = statCost(stats[key], range) * factor;
    scaled[key] = range[0] + (range[1]-range[0]) * (newCost/10);
  }
  return scaled;
}
function normalizeCharacter(raw){
  if(!raw || typeof raw!=='object') return null;
  if(typeof raw.id!=='string' || !raw.id) return null;
  const num=(v,min,max,dflt)=> (typeof v==='number' && isFinite(v)) ? Math.min(max,Math.max(min,v)) : dflt;
  const str=(v,max,dflt)=> (typeof v==='string' && v.trim()) ? v.trim().slice(0,max) : dflt;
  const hex=(v,dflt)=> (typeof v==='string' && HEX_COLOR_RE.test(v)) ? v : dflt;
  const raw_build = raw.build||{}, raw_hair = raw.hair||{}, raw_stats = raw.stats||{}, raw_special = raw.special||{};
  return {
    id: raw.id,
    name: str(raw.name, 16, 'Fighter'),
    beltRank: BELT_CHOICES.includes(raw.beltRank) ? raw.beltRank : null,
    outfit: raw.outfit==='spandex' ? 'spandex' : 'gi',
    gi: hex(raw.gi, '#16bcbc'),
    build: { scale: num(raw_build.scale,...BUILD_RANGES.scale,1.0), girth: num(raw_build.girth,...BUILD_RANGES.girth,1.0) },
    skin: hex(raw.skin, '#e8b98f'),
    hair: { color: hex(raw_hair.color, '#2a2a2a'), style: HAIR_ORDER.includes(raw_hair.style) ? raw_hair.style : 'short' },
    beard: raw.beard===true || BEARD_ORDER.includes(raw.beard) ? raw.beard : false,
    glasses: GLASSES_ORDER.includes(raw.glasses) ? raw.glasses : 'none',
    glassesTint: TINT_ORDER.includes(raw.glassesTint) ? raw.glassesTint : 'black',
    stats: {
      maxHp: num(raw_stats.maxHp,...STAT_RANGES.maxHp,100),
      speed: num(raw_stats.speed,...STAT_RANGES.speed,1.0),
      power: num(raw_stats.power,...STAT_RANGES.power,1.0),
      defense: num(raw_stats.defense,...STAT_RANGES.defense,1.0),
    },
```

(The rest of `normalizeCharacter` — `special:`, `custom:`, and its closing — is unchanged; this replacement only touches through the `stats:` block.)

Then add the new names to `exportsObj` in `game-logic.js:469-476`:

```js
const exportsObj = {
  GOLD, KYU_RANKS, DAN_RANKS, BELT_TABLE, getBelt, giAboveBlue, GI_BLACK, GI_WHITE, BELT_CHOICES, beltLabel,
  CHARACTERS, CharacterStore, SharedStore,
  HAIR_ORDER, BEARD_ORDER, GLASSES_ORDER, TINT_ORDER, SPECIAL_TYPE_IDS, normalizeCharacter,
  MOVES, PUNCHES, KICKS, GRAV, JUMP_V, CLINCH_RANGE, CLINCH_WINDOW, REVERSAL_WINDOW, ROUND_TIME, WINS_NEEDED, TOURNEY_ROUND_TIME,
  computeDamage, fh, bodyRect, rectsOverlap, inClinchRange, faceDir, moveDir,
  SUPPORTED_LANGS, I18N, t, detectDefaultLang,
  STAT_RANGES, BUILD_RANGES, STAT_BUDGET, BUILD_BONUS_WEIGHT,
  statCost, buildBonus, totalStatCost, statBudgetNet, maxAffordableStat, rescaleStatsToBudget,
};
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `node --test game-logic.test.js`
Expected: PASS (all tests, including the pre-existing ones — this confirms the `normalizeCharacter` refactor didn't change clamping behavior).

- [ ] **Step 5: Commit**

```bash
git add game-logic.js game-logic.test.js
git commit -m "Add stat-budget cost formula to game-logic.js"
```

---

### Task 2: Rebalance Sensei Rob, verify the built-in roster fits the budget

**Files:**
- Modify: `game-logic.js:41-45` (Rob's `CHARACTERS` entry)
- Test: `game-logic.test.js`

**Interfaces:**
- Consumes: `statBudgetNet`, `STAT_BUDGET`, `CHARACTERS` (from Task 1 / existing)
- Produces: nothing new — this task only changes data + adds a regression test.

- [ ] **Step 1: Write the failing test**

Add to `game-logic.test.js`:

```js
test('CHARACTERS: every built-in except Sensei Rob fits the stat budget; Rob is a documented exception', () => {
  for(const c of CHARACTERS){
    const net = statBudgetNet(c.stats, c.build);
    if(c.id==='rob'){
      assert.ok(net > STAT_BUDGET, 'Rob is expected to be the documented over-budget exception');
      assert.ok(Math.abs(net - 27.23) < 0.05, `Rob's net cost should be ~27.23, got ${net}`);
    } else {
      assert.ok(net <= STAT_BUDGET, `${c.name} is over budget (${net} > ${STAT_BUDGET})`);
    }
  }
});
test('Sensei Rob: faster than every other built-in, tougher than his near-average build implies', () => {
  const rob = CHARACTERS.find(c=>c.id==='rob');
  const others = CHARACTERS.filter(c=>c.id!=='rob');
  assert.ok(others.every(c=>rob.stats.speed > c.stats.speed), 'Rob should be the fastest built-in');
  assert.ok(rob.stats.defense > 1.1, 'Rob should be noticeably tougher than a defense of ~1.0');
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test game-logic.test.js`
Expected: FAIL — Rob's current `speed:1.05` is not faster than Dori's `1.32`, so the "fastest built-in" assertion fails.

- [ ] **Step 3: Update Rob's stats**

In `game-logic.js`, change Rob's `CHARACTERS` entry (currently lines 41-45):

```js
  { id:'rob', name:'Sensei Rob', beltRank:'dan1', outfit:'gi',
    build:{scale:1.02,girth:1.0}, skin:'#e8b98f', hair:{color:'#8a6d4a',style:'short'}, beard:false,
    glasses:'sensei',
    stats:{maxHp:110,speed:1.05,power:1.05,defense:1.08},
    special:{name:'Renraku', type:'combo'} },
```

to:

```js
  { id:'rob', name:'Sensei Rob', beltRank:'dan1', outfit:'gi',
    build:{scale:1.02,girth:1.0}, skin:'#e8b98f', hair:{color:'#8a6d4a',style:'short'}, beard:false,
    glasses:'sensei',
    // ponytail: deliberate over-budget exception (net cost ~27.23 vs the 25-point
    // budget) — the sensei/final-boss is faster than the rest of the roster and
    // tougher than his near-average build (scale 1.02/girth 1.0) would otherwise
    // justify. Budget enforcement is UI-only (see the balance design spec), so this
    // needs no code-level bypass — don't "fix" this to fit the budget.
    stats:{maxHp:110,speed:1.33,power:1.05,defense:1.15},
    special:{name:'Renraku', type:'combo'} },
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `node --test game-logic.test.js`
Expected: PASS (all tests).

- [ ] **Step 5: Commit**

```bash
git add game-logic.js game-logic.test.js
git commit -m "Rebalance Sensei Rob as the documented stat-budget exception"
```

---

### Task 3: New I18N strings — stat budget label and hittability hint

**Files:**
- Modify: `game-logic.js` (I18N object, immediately before its closing `};` at line 460)
- Test: `game-logic.test.js` (no new test needed — the existing completeness test at line ~259 already iterates every `I18N` key)

**Interfaces:**
- Produces: `I18N.statBudgetLabel`, `I18N.buildHitHint` (both consumed by Task 6 in `index.html` via the existing `t(lang, key)`)

- [ ] **Step 1: Add the new keys**

In `game-logic.js`, immediately before the line ``};`` that closes the `I18N` object (right after the `belt_dan5` entry), add:

```js
  statBudgetLabel:{en:'STAT BUDGET',de:'PUNKTEBUDGET',es:'PRESUPUESTO DE STATS',it:'BUDGET STATISTICHE',fr:'BUDGET DE STATS',hu:'PONTKERET'},
  buildHitHint:{en:'Bigger = easier to hit',de:'Größer = leichter zu treffen',es:'Más grande = más fácil de golpear',it:'Più grande = più facile da colpire',fr:'Plus grand = plus facile à toucher',hu:'Nagyobb = könnyebb eltalálni'},
```

- [ ] **Step 2: Run the existing i18n completeness test to verify the new keys pass it**

Run: `node --test game-logic.test.js`
Expected: PASS — the pre-existing "every I18N key has every language" test automatically covers the 2 new keys; no new test to write.

- [ ] **Step 3: Commit**

```bash
git add game-logic.js
git commit -m "Add i18n strings for the stat budget bar and hittability hint"
```

---

### Task 4: Live budget enforcement on the Create Fighter stat sliders

**Files:**
- Modify: `index.html:983` (add budget-baseline state, right after `let draft=null, editingId=null;`)
- Modify: `index.html:994-995` (`enterCreate`/`editCustom` — reset budget baseline)
- Modify: `index.html:1034-1041` (`readUIIntoDraft` — add the clamp call and the new `clampDraftStatsToBudget` function)
- Test: manual (this is DOM/canvas UI code, outside `game-logic.test.js`'s scope — see `CLAUDE.md`'s "Testing WebGL visuals" note for why this project verifies UI by running it, not by unit test)

**Interfaces:**
- Consumes: `maxAffordableStat(key, stats, build)`, `rescaleStatsToBudget(stats, build)`, `STAT_RANGES`, `STAT_BUDGET`, `statBudgetNet` (all global — `game-logic.js` is loaded via `<script>` before `index.html`'s own script runs, exposing these as plain globals, same as `CHARACTERS`/`normalizeCharacter` already are).
- Produces: `prevStats`/`prevBuild` (module-level state), `resetBudgetBaseline()`, `clampDraftStatsToBudget()` — both consumed by Task 5 and Task 6.

- [ ] **Step 1: Add budget-baseline tracking state and helper**

In `index.html`, immediately after the line `let draft=null, editingId=null;` (around line 983), add:

```js
let prevStats=null, prevBuild=null;
function resetBudgetBaseline(){ prevStats={...draft.stats}; prevBuild={...draft.build}; }
```

- [ ] **Step 2: Reset the baseline whenever a draft is (re)loaded**

Change:

```js
function enterCreate(){ Audio.sfx('click'); state='create'; draft=newDraft(); editingId=null; syncUIFromDraft(); }
function editCustom(c){ Audio.sfx('click'); draft=JSON.parse(JSON.stringify(c)); editingId=c.id; syncUIFromDraft(); }
```

to:

```js
function enterCreate(){ Audio.sfx('click'); state='create'; draft=newDraft(); editingId=null; syncUIFromDraft(); resetBudgetBaseline(); }
function editCustom(c){ Audio.sfx('click'); draft=JSON.parse(JSON.stringify(c)); editingId=c.id; syncUIFromDraft(); resetBudgetBaseline(); }
```

- [ ] **Step 3: Add the clamp function and call it from `readUIIntoDraft`**

Change:

```js
function readUIIntoDraft(){
  draft.name=createUI.name.value; draft.special.name=createUI.specialName.value;
  draft.skin=createUI.skin.value; draft.hair.color=createUI.hairColor.value; draft.gi=createUI.outfitColor.value;
  draft.stats.maxHp=parseFloat(createUI.hp.value); draft.stats.speed=parseFloat(createUI.speed.value);
  draft.stats.power=parseFloat(createUI.power.value); draft.stats.defense=parseFloat(createUI.defense.value);
  draft.build.scale=parseFloat(createUI.scale.value); draft.build.girth=parseFloat(createUI.girth.value);
  draft.special.type=createUI.specialType.value;
}
```

to:

```js
function readUIIntoDraft(){
  draft.name=createUI.name.value; draft.special.name=createUI.specialName.value;
  draft.skin=createUI.skin.value; draft.hair.color=createUI.hairColor.value; draft.gi=createUI.outfitColor.value;
  draft.stats.maxHp=parseFloat(createUI.hp.value); draft.stats.speed=parseFloat(createUI.speed.value);
  draft.stats.power=parseFloat(createUI.power.value); draft.stats.defense=parseFloat(createUI.defense.value);
  draft.build.scale=parseFloat(createUI.scale.value); draft.build.girth=parseFloat(createUI.girth.value);
  draft.special.type=createUI.specialType.value;
  clampDraftStatsToBudget();
}
// Keeps the draft budget-legal every frame. Build-slider changes (which move how much
// budget is available) proportionally rescale all 4 stats — same behavior Randomize
// uses. Stat-slider changes only cap the one the player is dragging, and never reduce
// it below where it already was — so loading an already-over-budget saved fighter
// (grandfathered, see the balance design spec's Non-goals) locks further increases
// instead of silently shrinking it.
function clampDraftStatsToBudget(){
  const buildChanged = draft.build.scale!==prevBuild.scale || draft.build.girth!==prevBuild.girth;
  if(buildChanged){
    draft.stats = rescaleStatsToBudget(draft.stats, draft.build);
  } else {
    for(const key of ['maxHp','speed','power','defense']){
      if(draft.stats[key] !== prevStats[key]){
        const cap = Math.max(maxAffordableStat(key, draft.stats, draft.build), prevStats[key]);
        if(draft.stats[key] > cap) draft.stats[key] = cap;
      }
    }
  }
  createUI.hp.value=draft.stats.maxHp; createUI.speed.value=draft.stats.speed;
  createUI.power.value=draft.stats.power; createUI.defense.value=draft.stats.defense;
  prevStats={...draft.stats}; prevBuild={...draft.build};
}
```

- [ ] **Step 4: Manual verification**

Run: `python3 -m http.server 8000`, open `http://localhost:8000`, go to **Create Fighter**.

1. Drag the Speed slider all the way to its maximum, then drag Defense up too.
   Expected: Defense stops rising before reaching its own maximum — it visibly snaps
   back down each time it would push the total over budget, since Speed is already
   spending a large share.
2. With any stat slider maxed against the budget, drag Girth up.
   Expected: the previously-capped slider can now move further right (bigger build
   granted more budget).
3. Drag Girth back down toward its minimum with stats near the ceiling.
   Expected: the 4 stat sliders visibly move left together (proportional rescale) —
   confirmed further by Task 5/6's budget-bar readout once added, but the slider
   positions moving is enough to verify this step now.
4. Open the browser console and run `Object.assign(draft.stats,{maxHp:140,speed:1.35,power:1.4,defense:1.2}); syncUIFromDraft(); resetBudgetBaseline();` to simulate loading an old over-budget fighter, then drag the HP slider up slightly.
   Expected: HP does not decrease on its own, but also cannot be dragged any higher
   than its current position (locked, not shrunk).

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "Enforce the stat budget live on Create Fighter's sliders"
```

---

### Task 5: Make 🎲 Randomize budget-aware

**Files:**
- Modify: `index.html:1011-1027` (`randomizeDraft`)

**Interfaces:**
- Consumes: `rescaleStatsToBudget` (Task 1), `resetBudgetBaseline` (Task 4)

- [ ] **Step 1: Rescale the random roll before applying it**

Change the end of `randomizeDraft()` — currently:

```js
  draft.stats.maxHp=Math.round(84+Math.random()*52);
  draft.stats.speed=+(0.85+Math.random()*0.45).toFixed(2);
  draft.stats.power=+(0.85+Math.random()*0.5).toFixed(2);
  draft.stats.defense=+(0.85+Math.random()*0.3).toFixed(2);
  draft.special.type=pick(SPECIAL_TYPES).type;
  draft.special.name=pick(SPECIAL_NAMES);
  syncUIFromDraft(); Audio.sfx('click');
}
```

to:

```js
  draft.stats.maxHp=Math.round(84+Math.random()*52);
  draft.stats.speed=+(0.85+Math.random()*0.45).toFixed(2);
  draft.stats.power=+(0.85+Math.random()*0.5).toFixed(2);
  draft.stats.defense=+(0.85+Math.random()*0.3).toFixed(2);
  draft.stats=rescaleStatsToBudget(draft.stats, draft.build);
  draft.special.type=pick(SPECIAL_TYPES).type;
  draft.special.name=pick(SPECIAL_NAMES);
  syncUIFromDraft(); resetBudgetBaseline(); Audio.sfx('click');
}
```

- [ ] **Step 2: Manual verification**

In the running app's Create Fighter screen, open the browser console and run:

```js
for(let i=0;i<20;i++){ randomizeDraft(); console.log(statBudgetNet(draft.stats, draft.build).toFixed(2)); }
```

Expected: all 20 printed values are `<= 25.00` (allow float noise up to `25.01`).

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "Make Randomize always produce a budget-legal fighter"
```

---

### Task 6: Budget bar and hittability hint in the Create Fighter UI

**Files:**
- Modify: `index.html:1120-1135` (inside `drawCreate()`, the stats/build column)

**Interfaces:**
- Consumes: `statBudgetNet`, `STAT_BUDGET` (Task 1), `I18N.statBudgetLabel`/`I18N.buildHitHint` via `t(lang,key)` (Task 3)

- [ ] **Step 1: Add the budget bar next to the STATS header**

Change:

```js
  ctx.fillStyle=GOLD; ctx.font='bold 15px "Trebuchet MS"'; ctx.fillText(t(lang,'stats'),RX,74);
  statRow(104,t(lang,'hp'),         draft.stats.maxHp,              createUI.hp);
```

to:

```js
  ctx.fillStyle=GOLD; ctx.font='bold 15px "Trebuchet MS"'; ctx.fillText(t(lang,'stats'),RX,74);
  const budgetRemaining=STAT_BUDGET-statBudgetNet(draft.stats,draft.build);
  ctx.fillStyle=budgetRemaining<0?'#e04030':'#8a7d5c'; ctx.font='11px "Trebuchet MS"';
  ctx.fillText(t(lang,'statBudgetLabel')+': '+budgetRemaining.toFixed(1)+' / '+STAT_BUDGET,RX+90,74);
  statRow(104,t(lang,'hp'),         draft.stats.maxHp,              createUI.hp);
```

- [ ] **Step 2: Add the hittability hint under the Girth row**

Change:

```js
  ctx.fillStyle=GOLD; ctx.font='bold 15px "Trebuchet MS"'; ctx.fillText(t(lang,'build'),RX,240);
  statRow(264,t(lang,'heightStat'), draft.build.scale.toFixed(2),   createUI.scale);
  statRow(298,t(lang,'girthStat'),  draft.build.girth.toFixed(2),   createUI.girth);
```

to:

```js
  ctx.fillStyle=GOLD; ctx.font='bold 15px "Trebuchet MS"'; ctx.fillText(t(lang,'build'),RX,240);
  statRow(264,t(lang,'heightStat'), draft.build.scale.toFixed(2),   createUI.scale);
  statRow(298,t(lang,'girthStat'),  draft.build.girth.toFixed(2),   createUI.girth);
  ctx.fillStyle='#8a7d5c'; ctx.font='11px "Trebuchet MS"'; fitText(t(lang,'buildHitHint'),RX,316,300,11,false);
```

- [ ] **Step 3: Manual verification**

Run: `python3 -m http.server 8000`, open `http://localhost:8000`, go to **Create Fighter**.

1. Confirm a line reading e.g. `STAT BUDGET: 9.7 / 25` appears next to the STATS
   header and updates live as sliders move.
2. Drag a stat slider until it's capped (per Task 4's verification) and confirm the
   budget readout shows `0.0 / 25` (not negative) at that point.
3. Confirm the line "Bigger = easier to hit" (or its translation) appears below the
   Girth slider and doesn't overlap the "My Fighters" section below it.
4. Switch language (flag button, main menu) to German or Hungarian, re-enter Create
   Fighter, and confirm both new strings are translated and still fit without
   overflowing (per the project's existing `fitText` auto-shrink convention).

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Add stat-budget bar and hittability hint to Create Fighter"
```
