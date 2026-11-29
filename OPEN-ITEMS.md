# Umacalc — open items

Collection manager, deck planner, Team Trials builder and resource planner for
Umamusume: Pretty Derby (Global). One `index.html` in the house style from
`../PROJECT-HANDOFF.md`, plus a generated `data.js`. Storage key `umacalc.v1`.

## To do

- **Skill links.** Trainee and card panels now link to their GameTora pages. Skill names
  aren't linked: GameTora has no page per skill, and its skills list can't be opened at a given
  skill by link. Options to put to Steve: an in-app skill pop-up (description from `skills.json`,
  plus which trainees and cards give it), or another site that has per-skill pages.
  Steve chose to leave them unlinked for now (2026-10-17). Revisit only if he raises it.
- **Check the effect interpolation against the game.** `effAt()` interpolates linearly
  between GameTora's breakpoints (Lv 1, 5, 10 … 50) and floors. Effects with no value before
  their first breakpoint count as 0. One in-game check per rarity at LB1 or LB2 would settle it.
- Conditional unique effects (types 101–122, e.g. "bonus while friendship ≥ X") are not modelled.
  They get a flat `COND_UNIQUE` score credit and an asterisk.
- Planner's Items table and the Inventory tab share `root.plan.inv`. Planner is target-based and
  Inventory is max-everything. If Planner ends up redundant, fold it into Inventory.
- Deck scoring ignores the deck's trainee: growth bonuses, distance and the scenario. A per-trainee
  weighting (e.g. Long trainee → stamina cards worth more) would be the next step.

## Decided

- **Team builder: evolved skills and skill values** (2026-11-29; Steve: always assume evolved,
  and weigh skills by how useful their kind is).
  - *Evolution* (GameTora `pre_evo`): each card's P3 and P5 gold potential skills can evolve at the
    end of a career, some with two branches. data.js `u.ev = [[old, evolved, onGlobal]]`; once the
    potential level unlocks the old skill, the slot counts the evolved branch worth most there.
    Always assumed (no cost), and counted on Global ahead of release (Steve: due within a day or
    so), ignoring the data's Global flag. Names stay GameTora's fan translations until a data
    refresh after Global release. Aptitudes never change with evolution.
  - *Skill kinds* (build_data `skill_kind`, from effect types): acceleration 31, velocity 27/22/48,
    recovery 9, gate 10, passive stat 1-5, navigation 6/8/13/14/28/29/35, debuff = a negative
    effect aimed at others; plus the race phase from the conditions (late: final corner, last
    straight/spurt, remaining distance, phase ≥ 2; early: always / start count).
  - *Values* (Settings → Skill value ×): acceleration 1.5, velocity 1.2, recovery 1, gate 1,
    passive 0.8, navigation 0.3, debuff 0.2, other 0.5. Timing (`SK_TIME`): acceleration ×1 start,
    ×0.5 mid, ×1.2 late; velocity ×0.6 / 0.9 / 1.2; recovery ×0.8 late. Recovery by race
    (`SK_HEAL`): Sprint 0.4, Mile and Dirt 0.7, Medium 1, Long 1.3. Several kinds: best in full,
    the rest at half. Sources: games.gg skill tier list (Nov 2026), GuruGamer Team Trials guide.
  - Skills that work anywhere now count too (they separate trainees even if not slots), so the
    defaults came down to Normal 1 / Gold 2 to keep the spread about where it was (Global trainees
    at P5: SD ~3.5 points across trainees, as before; one grade step ~7). Saved settings still on 1.5 / 3 move automatically.
  - Teams table Skills column shows the skill points; hover lists each skill and its points.

- **Trials: Clear matches, and the support card bonus** (2026-11-29; Steve asked).
  - *Clear matches* (under the Matches log) deletes every match and the settled-replacement marks;
    the lineup, copy numbers and support bonus stay. Delete Trials data still wipes everything.
  - *Support bonus %* sits in the Add match header. It is today's account-wide bonus (levelled
    support cards, max 50%), saved on each new match (`r.sb`) and shown in the log's Bonus column.
    Editing a match edits only that match's bonus; blank = not recorded, counted as today's.
  - GameTora: score modifiers add, so a score = base × (1 + bonus + ace bonus). Every figure
    compared across matches (averages, spread, sparklines, charts, races, team, replacement
    Before/After/Race Δ/Team Δ) restates each score at today's bonus (`scNow`); `aceAdj` removes
    the ace part. The match log shows totals as entered. The relative-score test and Best ace
    were already immune (same bonus within a match).
  - Fixed on the way: a failed Add (missing score or place) no longer wipes what was typed.
- **No opponent rating bonus** (2026-11-29; Steve). It is a per-match % (GameTora: ~50% at 100k
  opponent rating, ~80% at 150k) but the game only shows it inside each point breakdown, so
  entering it would mean digging through every score. Left off: the relative-score verdicts, Best
  ace and Top % cancel it anyway; raw averages carry it as noise.

- **Compare can weigh two kept entries** (2026-11-25; Steve asked). A Candidate select next to
  Existing: "New" (the editable draft, as before) or any other kept entry, grouped by tier, so a
  grand-parent can be weighed against a parent. With a kept candidate the buttons become
  Delete <existing> / Delete <candidate> (each confirmed); the delta tables work the same.
- **Parents trainee picker filters as you type** (2026-11-25; Steve: "Ta" should keep only names
  containing "ta"). A text box with a drop-down list (`cbOpen`/`cbDraw`), matched on the name only,
  names starting with the text first. Arrows move, Enter or click picks and moves on to Label,
  Escape or leaving puts the current pick back. Used in both the register form and Compare.
  White sparks use the same picker (2026-11-25; Steve couldn't pick Japanese Oaks from the
  browser's native datalist): races and scenarios are tagged, an exact name ranks first, Enter
  picks the highlighted spark and opens the next row, text that matches nothing is kept as
  typed, and a name typed in another case takes the list's spelling. `index.html` loads
  `data.js?v=<built>` (build_data.py rewrites the tag), so a cached old data.js without `wf` can't
  be paired with a new page; if `wf` is ever missing the list falls back to all white skills.
- **White sparks come from GameTora's factor list** (2026-11-25; Steve: race sparks were
  missing, and "Best in Japan" can't be inherited). `D.wf` = skill sparks (447), G1 race sparks
  (35) and scenario sparks (5 named on Global). Trainee-specific evolved skills have no spark, and
  neither do gold skills: their white base carries it (Concentration ← Focus). `D.wf.base` maps
  gold skill id → that white spark, so Hint Sources lists a parent with Focus under Concentration,
  marked "Focus ★★★". Free text is still accepted in the Parents form.
- **Hint Sources, first working pass** (2026-11-25). Each tracked skill is its own collapsible
  card (state in `root.plan.open["hs"+id]`): name, surface/distance/style tags, counts, and three
  lists, owned first. Support cards (hint or event, with banners), trainees that learn it (Innate
  or P2–P5, owned stars/potential, "locked" below the level, hint Lv), and registered parents
  carrying it as a white spark (matched by name, any case). The skill box takes any case and a
  unique part of a name; Enter adds; uniques are excluded. Newest skill goes on top. No longer
  under construction.
- **Parents tab** (2026-11-15). Sub-tabs Parents, Grand-Parents, GGP and Compare. An entry is a
  trainee, a label, the in-game score (to find it in the game's list), a blue spark, a pink spark,
  the green (always the trainee's own unique; 0 stars = none) and any number of whites (typed by
  name with a skill list; races and scenarios typed freely). Each spark takes 1–3 clicked stars.
  Compare puts a candidate beside a kept entry of the chosen tier, with deltas for score, every
  spark and the white list, and Add as new / Replace / Reject. Replace keeps the old label when
  the candidate has none. No longer under construction. Stored as `root.par = {list: [{id, tier,
  uma, label, sc, b: {t, n}, k: {t, n}, g, w: [{s, n}]}], next}`.
- **Looks like RCalculator v2** (2026-11-14; Steve asked to match Calc v2's style). Panels, the
  modal, banners, slots and hover bubbles are square; buttons, inputs, pills and toggles stay
  round (one rule, last in the sheet). The masthead and tabs are a pinned top bar with underline
  tabs; under 660px the tab row scrolls sideways so the bar stays one row. The "i" helpers are a
  grey ring that turns blue on hover. Scroll padding follows the bar's height.
- **Owning beats the release date** (2026-11-14; Steve: GameTora's Global dates can lag, which
  locked new trainees out of his roster). `avail()` is true for anything owned, whatever its
  `release_en`. JP-only trainees can be given stars on Trainees; JP-only cards are listed under
  Supports → Show → JP only and can be given an LB. Once owned, an item counts as Global everywhere
  (team builder, Trials, Planner, Inventory) and loses its "JP · est" tag.
- **No ace bonus in the team builder** (2026-10-22). GameTora: the ace (position 1) gets +10% on
  all the points she earns, additive with the other modifiers. Steve's call: the builder doesn't
  score the ace role, because whoever is ace earns that bonus anyway; it just makes the trainee
  with the most winning potential (stats, aptitudes, skills) the ace. Trials lets the ace be
  changed by hand when another runner outperforms.
- **Unique skill star level in the team builder** (2026-10-22). GameTora's Team Trials scoring:
  a unique activation is worth 1,500 (Lv1) / 1,700 (Lv2) then +100 per level for 1–2★, and +500
  more at every level from 3★ (the upgraded unique). Fan guides: star rank sets the starting
  level (1★ Lv1, 2★ Lv2, 3★ Lv1, 4★ Lv2, 5★ Lv3) and three career fan milestones add up to three
  levels, assumed reached. So per activation 1★ 1,900, 2★ 2,000, 3★ 2,400, 4★ 2,500, 5★ 2,600
  (`UNIQ_PTS`). Slot score adds `skU` × (that − 1,900) / 100 wherever the unique can fire (works
  anywhere, or its tags match the slot). Settings → Unique star level, default 1: 5★ +7, 4★ +6,
  3★ +5, 2★ +1. The starting levels come from fan guides, not GameTora; check one in game if a
  number looks off.

- **Delete buttons** (2026-10-20). Each tab that stores data has a red "Delete … data" button at
  the bottom right; the `WIPE` map in index.html says which slice each tab owns. Settings' button
  is "Reset settings". Each asks for confirmation that names what goes. "Delete all data" is on
  both Settings and Data, and its confirmation suggests exporting a backup first. Aces, Parents
  and Data have no per-tab button: they store nothing of their own.
  - Planner owns targets and its filter.
  - Inventory owns item and shard counts.
  - Hint Sources owns its skill list.
  - Teams owns its three lists; Lowest aptitude and Alternatives belong to Settings.

- **Trials tab: a Team Trials log** (2026-10-18), modelled on the "TT" tab of Steve's sheet.
  - **Stored:** `root.tt = {lineup: 5×3 card ids (first = ace), rounds: [{t, e: [{id, di, sc, pl, v, a}] ×15}], ver, done}`.
  - **Each match records its own lineup,** so replacements come from the log and there is no
    manual Prior column.
  - **Lineup:** set by hand, or with Teams → "Use as Trials lineup" (ace first in each race).
  - **Entry:** one form per match, a placement and a score for all 15. Tab and Enter run through all 15 placings, then all 15 scores (2026-10-20). Enter moves to the next
    box. Steve's call was always both; commas are allowed. Old matches can be edited, keeping
    that match's trainees, or deleted.
  - **Trainee stats:** over a trainee's last N matches in that race (N = Settings → Matches
    averaged, default 15 like the sheet). Shows average, normalized (min to max across the 15),
    sample SD, CV, high, low, average placement and a trend line. (A placing Mode column was added
    2026-10-21 and replaced by Top % on 2026-10-22: it said nothing about how a runner compares
    with their race-mates.)
  - **Ace pick** (2026-10-22). The ace earns +10% of their own points, so the best ace is the
    race's highest scorer. Ace runs are divided back down by Settings → Ace bonus % (default 10;
    0 if scores are entered before the bonus), so the sitting ace isn't flattered by ~10%.
    **Top %** (current form: last N runs in the race, every role, ignoring the All / Ace / Not ace
    filter) = share of those matches where the runner outscored everyone else in the race.
    **Best ace** (head-to-head, all data, 2026-10-22): for each pair of the race's current runners,
    every match both ran in that race gives one edge, the ratio of their adjusted scores; same match
    means same opponents and conditions, so match-to-match swings cancel. The tag goes on the
    runner with the largest summed average edge. On a challenger it shows the edge over the current
    ace ("+6.2%"); on the ace, the hover gives the lead over the runner-up, with the shared-match
    count. Colour: green when the paired t reaches 2, amber unclear (hover: shared matches still
    needed, from `needPaired`, "100+" past 100), grey under 3 shared matches.
  - **Tests use all data; displays use the last N** (2026-10-22; Steve's call). A trained copy
    doesn't change, so its old matches count as much as new ones, and the inflation-free and ace
    adjustments handle drift. So the Replacements trainee test and Need use every match
    before the swap (outgoing copy, that race) and every match after it up to the next swap; Need
    is a true countdown again ("100+" past 100). Raw figures that drift with score inflation stay
    on N either side: Before/After averages, Race Δ, Team Δ and its verdict, Place. The Trainees
    table (Avg, SD, Top %, trends, Replace rank) stays on the last N as current form. (Briefly on
    2026-10-22 the estimates were capped at the N-match window instead; replaced by this.)
  - **Replace ranking:** ascending by average − λ·SD, with λ = Settings → Consistency weight,
    default 0.5. A steady low scorer goes first; when averages are close, the erratic one does.
  - **Races table:** race totals per match, plus the team total.
  - **Matches log** collapses (2026-10-22), like the Planner's sections; the open/closed state is
    remembered in `root.plan.open.ttLog`.
  - **Replacements:** for each swap, the replaced trainee's last N matches in that race against
    the newcomer's matches since, plus the same windows for the race total and the team total.
    Each window is bounded by that race's previous and next swaps. Verdict is Welch's t:
    |t| ≥ 2 is Better or Worse, below that Unclear, fewer than 3 matches since is Too early.
  - **Checked against the sheet's 15 matches:** every average, normalized %, race total and
    placement average matched. Std Dev differs on purpose: the sheet's High, Low and SD formulas
    cover columns 1–10, the oldest 10, since column 15 is newest. The app uses the same window as
    the average.
  - **The sheet's history was loaded once** into Steve's own browser (2026-10-18) by a temporary
    seed, since removed. The app starts empty for everyone else.
  - **Inflation-free tests** (2026-10-18; Steve: "points naturally rise over time"). The trainee
    verdict and "Need" use each score as a share of the other 14 in the same match, with the ace
    bonus taken out of every score (`aceAdj`; fixed 2026-10-22, before which a swap that changed
    the ace role was off by ~10%). The verdict's hover says so, with the match counts.
  - **Δ is the plain trainee change** (2026-10-22; Steve: the teammate-share "Δ adj" was
    excessive next to Team Δ). Δ = After average ÷ Before average − 1, the same raw numbers the
    row shows. When the ace role differs between the two sides, its hover gives the ace-run counts,
    since ace scores carry the bonus.
    Before/After still show raw averages; Race Δ and Team Δ stay raw.
  - **"Need":** the extra matches the gap seen so far needs to reach |t| = 2, or "can't confirm"
    when the gap is too small to prove against the before sample. Rough guide from his sheet's
    spread (CV ≈ 16%): a +12k swap shows in about 4–5 matches, +8k in about 10, under about 5k
    never.
  - **Reverts:** swapping back to whoever the race's last swap took out marks that swap
    "reverted at N" and adds a Revert row with no test. The trainee's stats were never split.
    A swap's "before" is the outgoing copy's own last N matches in that race, so it reaches back
    past a revert.
  - **Copies (v1, v2 …):** `root.tt.ver[id]` is the current trained copy of a card; entries store
    `e.v`. "+v" on a lineup slot starts the next copy, and "−v" takes it back until it has a
    match. A new copy is tested as "v1 → v2", like a swap. Trainee stats and the replace ranking
    use the current copy only.
  - **Place trend and charts** (2026-10-21). A Place trend sparkline sits beside Place (1st at
    the top; sorts by places gained per match, improving first). Clicking either trend line opens
    a chart of that copy's full history in that race: every match as a point on Match × Score
    (or Place) axes, with an n-match moving average (Settings → Moving average, default 8; 2026-10-21). Before
    the nth match the average covers every match so far, whatever n is. Score/Place buttons switch between the two.
  - **Ace tracking** (2026-10-22). Each entry stores `e.a` (1 = that race's ace). Older matches
    were saved in lineup order, ace first, so the first runner of each race is migrated as ace.
    The lineup's first slot is the ace; "A" on another slot swaps it into first. Each lineup "A" has a
    hover bubble explaining the swap (2026-10-22); the form's toggle has a plain title. The match form
    has an "A" toggle per runner, defaulting to the lineup's ace (or the saved one when editing),
    so a match can record a different ace. Ace changes are not replacements and open no test.
    The Trainees table marks the current ace and has All / Ace / Not ace buttons that limit every
    figure, the sparklines and the replace rank to runs in that role. The chart shows ace runs as
    solid dots on a shaded band and other runs hollow, with a dashed line at each role change, and
    the same role buttons (they filter the points and the moving average). The Matches log puts a
    gold "A" beside a race total when that race's ace changed from the match before (hover: who →
    who).
  - **Accept / Revert** (2026-10-21; Steve wanted a way to clear replacements). Accept closes a
    swap's test. Revert puts the outgoing copy back in the newcomer's slot (copy number too) after
    a confirmation; it's disabled once the newcomer has left the slot or the old trainee runs
    elsewhere. Both store `root.tt.done[key] = "a" | "r"`, keyed by the swap match's time, race and
    copies, and drop the row from the table. Swaps the log itself shows as reverted are settled
    automatically. "Settled · N" shows them again, dimmed; Undo reopens a marked one until the log
    shows the swap back.

- **Aces** (built 2026-10-18, made per pin the same day). Each race has one ace, listed first with
  a gold "Ace" tag. Each Must include row has an **Ace** tick (`pin.ace`). The builder picks these
  aces; that's unrelated to the Aces tab, which holds aces the user enters for another game mode.
  - `aceMatch()` gives as many ticked pins as possible a race of their own: most aces first,
    then best fit. A pin qualifies for a race when it has a slot there at Lowest aptitude and its
    race lock allows it. It searches every assignment, remembering results by race and pins used.
    Matched pins are locked to their race, then the usual solve runs.
  - Each race's ace is its matched pin, else its best runner. Unticked pins are ordinary runners.
  - A ticked pin that couldn't get a race is listed in an amber "Not ace" line. That happens when
    two want the same race, more than five are ticked, or none of its races meets Lowest aptitude.
  - **Comparison teams** (2026-10-18). Every build also solves "No ace locks" (same rules
    without the Ace ticks; only when some are ticked) and "Unrestricted" (no Must include,
    Prefer or Exclude; only when any are set). Both are added on top of the Alternatives count
    and sorted into the ranked table by score, tagged with a blue pill. Δ and "vs best" compare
    against your rules' best team, which is the one shown after a build. A comparison team that
    duplicates one already in the list is skipped.
  - This replaced the global Settings checkbox "Force must include into ace role?". Pins saved
    before then take that checkbox's old value; it defaulted to on.
  - **Why two stages and not one flow:** pinned and unpinned runners merge at the shared style
    slot, so a single min-cost flow can't count pinned aces per race.
- **Skills in the slot score** (2026-10-18). `build_data.py` tags each skill with the distances,
  styles and surfaces its activation conditions name (equality tests only; groups are combined).
  `skillFit()` adds +1.5 for each normal and +3 for each gold or unique skill tied to the slot.
  It counts the unique skill, the innate skills, and potential skills already unlocked at the
  trainee's potential level. Skills that work anywhere don't count. Dirt counts as a mile on
  dirt. Example: Quercus Civilis Air Groove at P5, Mile Pace, gets 4 skills for +7.5, about one
  B. The team table's Skills column shows the count, with skill names on hover. Points are
  editable in Settings.
- **Trainees → Show** is a checkbox group (Owned, Not owned, Target, JP only). Ticked categories
  are combined with Any (OR, the default) or All (AND), so Target + JP only can mean either; nothing ticked shows
  everyone. This replaced the dropdown on 2026-10-18.
- **Settings tab** (`root.cfg`, defaults in `CFG_DEF`, shape repaired by `cfgNorm`). It holds
  every team-building value: grade factors S–D, extra-fix ×, Prefer bonus, growth and base-stat
  weights, the per-race stat weights, skill-match points, plus Lowest aptitude and Alternatives (mirrored
  from Teams). Any change drops the built team so the next Build uses the new values.
- **Star-up shard costs** are 50 / 100 / 200 / 300 per step (650 from 1★ to 5★). These came
  from JP guides, and Steve confirmed them for Global on 2026-10-17.
- **Hint-level costs** (`HINT_COST`, confirmed by Steve 2026-10-17). They apply to the 3 innate
  and 4 potential skills, max Lv3. Normal skills: Book ×4, then Book ×8, then Textbook ×6;
  Glimmer 5 / 10 / 15. Rare skills: Rare Book ×8, then ×16, then Rare Textbook ×12; Glimmer
  20 / 40 / 60.
- **Pins lock a race only** (2026-10-17). The style dropdown was removed, and older saved style
  locks are cleared on load. The ⚑ and ♡ markers sit beside the Must include and Prefer headings.
- **Data comes from GameTora's public JSON** (`tools/build_data.py`). The app filters on
  `release_en <= today` at runtime, so new Global releases show up without editing code. Rebuild
  `data.js` only when GameTora adds new trainees or cards.
  `py -I tools/build_data.py <some-empty-download-dir>`
- **Inventory = what it takes to max every switched-on trainee:** 5★, P5, and Lv3 hints on
  all seven hint-able skills (3 innate, 4 potential). Owned trainees are on by default and unowned ones off
  (`root.inv.on`). Shards are per trainee, so the still-needed count sums each trainee's own
  shortfall; one trainee's surplus never covers another. Hint levels are stored on the owned
  trainee as `root.umas[id].h = {skillId: level}`, covering the 3 innate and 4 potential skills.
  A potential skill stays locked until its potential level is reached.
- **Planner Filter** (`root.plan.show`): owned trainees are shown by default; trainees marked Target are
  hidden until ticked. An unowned target plans from a fresh pull: base stars, P1, no hints, no
  shards owned. This replaced the "Targets only" checkbox on 2026-10-17.
- **JP-only trainees** (JP release ≤ today, not yet on Global) are listed on Trainees so they
  can be targeted. They can't be owned unless Data → Include JP-only is on.
- **Estimated Global release** (`estGlobal`) is a least-squares line of Global date against JP
  date. It is fitted on the last 365 days of Global releases, trainees and cards together, and is
  never earlier than tomorrow. Global covers about 1.35 JP days per day, so the gap shrinks. On
  2026-10-17 it agreed with GameTora's own forecasts to within days near term and about a month
  three years out.
- **Team Trials model:** 5 races (Sprint, Mile, Medium, Long, Dirt = dirt mile) × 3 runners,
  one character once across the whole team, and no style repeated within a race.
- **Slot score** = 100 × the product of three aptitude multipliers (surface, distance, style:
  S 1.03, A 1, B 0.93, C 0.6, D 0.3, E 0.1, F 0.05, G 0.02) × 0.85 for each additional aptitude below A. Lowest aptitude goes down to G (2026-10-18). A single B
  is cheap (one common spark), but several fixes compound: two Bs ≈ 0.74, three ≈ 0.58,
  B + C ≈ 0.47. This was Steve's call on 2026-10-17. Stats add to that, weighted per race
  (stamina counts 0 in Sprint and 1.2 in Long; wit gets +0.2 in every race, 2026-10-17, because skill activation runs on wit and Team Trials points come mostly from skills). Base stats at the owned star level add
  (weighted average − 85) / 4, a light tiebreak. Growth adds weighted average % × 0.6, so a
  fitting 20% bonus is worth about one B. It was doubled from 0.3 on 2026-10-17 because growth
  multiplies every training gain, while base stats are a one-time head start. Aptitude dominates; stats
  only break ties. "Sparks" = grade steps short of A, summed (B = 1, C = 2).
- **Prefer list:** +8 to that card's slots, about one B, so it wins any slot it is within
  8 points of. The bonus steers the solver, and so which teams get built. Since 2026-10-17 the
  ranked table sorts by plain score, so a team without a preferred trainee can rank first if it
  scores higher. The displayed score never includes the bonus. Marked ♡ in the team table. Pins (⚑) stay at +1000.
- **Solver:** exact min-cost flow (character → race/style slot → race, capacity 3 per race).
  Pinned trainees get +1000 and may take any grade. Alternatives are re-solves with one
  best-team member banned, then a second round on the three strongest; ranked by score, highest
  first (2026-10-17).
- **Support score** is a rough per-unit weighting (`W`) of effects at the card's current
  level. It ranks cards and fills decks. It is not a simulation.
- Unowned cards are shown at LB4. A card with no stored level is at its LB's max level.
  The planner stores a lower current level if one is entered.
- The friend slot draws from every available SSR, friend and group card at a chosen LB.
- Duplicate characters in a deck, including the trainee, are flagged, not blocked.

- **Trainee portraits are copied into `img/umas/<card_id>.png`.** They are GameTora's 128px
  thumbnails, about 6 KB each and about 1.7 MB in all, and the build script fetches only new ones.
  They are self-hosted rather than hotlinked so the app doesn't use GameTora's bandwidth or break
  when its paths change. The art is Cygames'; the footer credits both. If a takedown ever comes,
  delete `img/` and the panel drops the picture (`onerror` removes it).

## Ruled out

- Race-priority weighting in the team builder (2026-10-22): every race counts toward the same
  Team Trials total, so none is worth more than another.
- Monies (coin) costs for potential and hint levels: Steve chose to leave them out (2026-10-17).
- Hotlinking images from GameTora: it uses their bandwidth and makes the app depend on their paths.
