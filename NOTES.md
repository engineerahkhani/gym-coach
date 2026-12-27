# Pocket Coach (مربی جیبی) — Project Notes

Context file for continuing work in a new chat. Attach `~/Developer/gym-coach` and point Claude here.

## What this is
Single-file offline PWA (`index.html`, ~430 KB, fonts embedded) for one person's gym program. Persian, RTL, built for iPhone X width (375 px). Data lives only in the browser's localStorage (key `pocketcoach_v1`); backup/restore via JSON copy in Settings.

- Live: https://engineerahkhani.github.io/gym-coach/
- Repo: git@github.com:engineerahkhani/gym-coach.git
- Deploy: push to `main` → GitHub Pages. Bump `CACHE` in `sw.js` (`pocketcoach-vN`) on every release or phones keep the old version. On the phone, close and reopen the app twice after a deploy.
- When Claude writes files through the device bridge, it must use a NEW staged filename for every write (reusing a path can deliver the previous snapshot); verify with grep on the device before committing.
- Claude's cloud session cannot push (no network/SSH from the device bridge). Claude writes files + commits; the user runs `git push`. If git leaves lock files: `rm -f .git/index.lock .git/HEAD.lock .git/objects/maintenance.lock`.
- No Persian comments in code. Commit messages in English.

## Person (as of 2026-10-07)
- Note (2026-10-30): user had been logging barbell weight as plates-per-side; data was converted to total (2×side + bar) via a corrected backup. Abdomen 100 cm on 10-07 was measured midday after lunch — not a fasted baseline; first fasted measurement replaces it.
- Male, 178 cm, 85.5 kg, waist 92, abdomen (navel) 100. BMI ~27, abd/height 0.56 (target < 0.5 → ~89 cm).
- Goals in order: smaller belly, strength/agility, muscle/shape, consistency. Worried about face getting gaunt → slow loss (0.4–0.6 kg/week).
- No injuries, no meds, no supplements. Gets migraines when under-eating / meals too far apart.
- Bikes to the gym: downhill there, 20–30 min uphill back (or walks). Gym at ~14:00. Sleeps ~00–08.
- Procrastination is the main risk, not fitness. Short 20-min session exists for low-motivation days.
- Home cooking by spouse; rice at lunch, bread at dinner; oil/butter heavy; 1 egg/day; water ~2 glasses/day (too low).

## Training program (v29, back-friendly lighter block, 2026-12-26) — CURRENT
Data review 12-16..12-26: after the v25 volume increase, 8 sets left undone in two sessions, nearly every set at RIR 0 with lower loads, weight 83 -> 82 in 10 days (deliberate under-eating, faster than the 0.4-0.6 kg/week target), and lower-back pain since RDL on 12-20, still present on 12-26. User says v25 was too heavy and long. Changes (temporary, until 2 pain-free weeks):
- No loaded hinge / bent-over / heavy carry: `rdl`, `row`, `farmer` out of the rotation; hanging leg raise out of the B finisher.
- **A**: hinge 1, squat 3, bench 3, cablerow 3, legcurl 3, pushup 2, deadbug 2. Finisher deadhang 2.
- **B**: ohp 3 (do it seated), latpull 3, lunge 2, latraise 3, glutebridge 2. Finisher plank 2. (B list also starts with hinge 1.)
- **C**: hinge 1, hipthrust 3, incline 3, pullladder 3, goblet 2, dips 2, curl 2, skull 2. Finisher hollow 2 + sideplank 2.
- `hinge` (wall hip hinge, bodyweight form drill, 1x10, drawn figure, in `SHARED`) opens every gym session so the user relearns the hinge before RDL returns; skipped in the short version (`startWorkout` filters it). One anti-lordosis movement per session at the user's request: A deadbug, B glutebridge (pelvic-tilt cue added), C hollow hold.
- Coach review 12-27: `legcurl` 3 added to B (hamstrings 6 sets/week over two days, replacing the lost RDL volume); wider rep ranges where the smallest jump is large (latraise 12-20, curl 8-12, cablerow 8-12) to stop the load yo-yo seen in the logs; OHP cue now says seated. Advice given: same weight on all working sets (the user ramps every set), finish at RIR 1-2 instead of 0, walk daily while cycling is off, ~130 g protein.
- 15-17 sets + finisher per session (~45 min) instead of 20-25. `glutebridge` added to `HOME_IDS` so the gym library shows it.
- Return plan: when pain-free for 2 weeks, bring `rdl` back in B at 3 sets starting from 20 kg total, then `row` in A (or keep cablerow) and `farmer`. Do not go back to 4-set main lifts while the user is in a calorie deficit.

## Training program (v25, superseded by v29 above, hypertrophy update 2026-12-16)
Data review (Oct–Dec): main lifts regressed after a 3-week gap in Nov, protein ~60–90 g/day, low weekly sets for hamstrings/quads/side delts. Changes: squat/bench/RDL 4 sets; new `legcurl` (A) and `latraise` (B, dumbbell pair); goblet squat back in C; curl/skull 3 sets; burpee, crunch, knee raise dropped; side plank moved to C finisher. Lists in `WG`/`FING`. Leg volume is up again despite the uphill ride; watch recovery.

## Training program (v11, superseded by v25 above)
3 gym sessions/week (rotating A → B → C, app picks next) + 1 swim/tennis + rest. Uphill bike ride logged as "رکاب تا باشگاه".

- **A**: barbell squat 3×8–10, bench press 3×8–10, barbell row 3×8–12, plank 3×30–45s, farmer walk 2×30–40s. Finisher: dead hang 2×20–40s, hanging knee raise 2×8–12.
- **B**: dumbbell RDL 3×8–12, dumbbell OHP 3×8–12, lat pulldown 3×8–12, lunge 2×8–10/leg, dead bug 3×8–10. Finisher: hanging leg raise 2×6–10, crunch 2×12–20.
- **C**: hip thrust 3×10–12, incline DB press 3×8–12, seated cable row 3×10–12, pull-up ladder 3×(1 full + 3 negatives of 4 s; only full reps logged, `start:1`, range 1–3; at 3×3 the app says drop negatives and do 3×3–5), side plank 3×20–30s/side, DB curl 2×10–12, lying triceps ext 2×10–12. Finisher: dead hang 2×30–45 s. (v17; chin-up negatives moved out of the finisher.)
- Warm-up (4-item checklist inside the session): 5 min bike/treadmill, 10 bodyweight squats, shoulder circles + hip hinges, one light set of first exercise.
- Short version: first 3 exercises, 2 sets, no finisher.
- Leg volume was reduced (lunge 3→2, goblet squat removed, bike interval removed) because of the uphill ride home. Squat/RDL/hip thrust kept.

## Home session + bodyweight in gym (v21)
`W.H` (home calisthenics, `home:true`) is NOT in the rotation: `nextWorkout()` cycles only non-home keys (A→B→C). It starts on demand from a button in the «فعالیت‌های دیگر» card on Today (`data-start="H"`), like swim/tennis; logged as a normal session with `w:'H'` (`wlab` → «خانه»). The `settings.home` toggle is gone (key left harmless). Each gym session carries one bodyweight movement to learn: A `pushup`×2, B `burpee`×2, C `dips`×2 (`dips` added to `HOME_IDS` so the gym library shows it).

## Weights are totals (v25)
Every weight is entered, stored and shown as the TOTAL. Barbell: bar + plates (no more per-side input). Dumbbell pairs (`EX[id].db===2`: incline, ohp, rdl, lunge, curl, farmer, latraise): both dumbbells, `inc` 5. The small `.tot` hint under the number shows «هر طرف» / «هر دست» (`hintOf`, `splitOf`, `wtxt`, `incTxt`, `rndW` rounds pairs to 5). One-time migration `migrateDB()` doubles old per-dumbbell weights for `DB2_V1` ids and sets `settings.dbTotal=true` (runs in `load()` and backup import; old backups without the flag are converted on import). Do not put `dbTotal` in `DEFAULT.settings`.

## Bar weight (v21, input changed in v25)
For `EX[id].bar` exercises the set row takes **plates per side** (`data-f="side"`, header «هر طرف», step `inc/2`); stored `s.w` stays the TOTAL (`totalOf`/`sideOf`, `barOf(ex)` = `settings.barW` (20) or `settings.ezBar` (10) when `ex.bar===10`). A tiny `.tot` under the number shows the total. Suggestions, warm-ups, PR toast and plate calc print `wtxt()` = "۴۰ کیلو (هر طرف ۱۰)". Settings has «وزن میلهٔ خالی» and «میلهٔ خم پشت‌بازو». History/e1RM untouched (totals).
## Training modes (v16)
`settings.mode` = `gym` (default, the A/B/C program above) or `cali` (military-style calisthenics). Segment control in Settings → «برنامهٔ تمرینی». `MODES` holds per-mode `W`, `FIN`, `WARM`, labels, week text; `applyMode()` copies the active set into the globals `W`/`FIN`/`WARM` (called from `load()`, on switch, after restore/reset). `nextWorkout()` cycles only over sessions of the active mode (`session.mode`, missing = gym). History, nutrition, measures and activities are shared.

Calisthenics program (intermediate), keys '1'/'2'/'3', rest 45–60 s:
- **1 بالاتنه و تست‌محور**: push-up 4×12–20, pull-up 4×5–10, bench dips 3×8–15, air squat 3×20–30, plank 3×30–45 s. Finisher: hanging knee raise 2×, dead hang 2×.
- **2 پا و استقامت**: jump squat 3×10–15, walking lunge 3×12–16/leg, burpee 4×8–12, mountain climber 3×30–40 s, run intervals 1×8 rounds (20 s hard / 40 s easy). Finisher: sit-up 2×, side plank 2×.
- **3 کل بدن، مداری**: pike push-up 3×8–12, chin-up 4×6–10, diamond push-up 3×8–12, glute bridge 3×15–20, hollow hold 3×20–30 s, superman 3×12–15. Finisher: hanging leg raise 2×, crunch 2×.
- Warm-up checklist: jumping jacks/rope 60 s, arm + hip circles, 10 slow squats + 5 lunges/leg, 30 s high knees + 5 easy push-ups.
- New `EX` entries are tagged `c:1`; `CALI` = those ids, `SHARED` = bodyweight ids used by both programs; `libIds()` filters the library by mode; `altOf(id)` uses `altc` (calisthenics alternate) when present (dead hang → plank, chin-up negative → dead hang).
- Progression: all bodyweight ids are in `PROG.bodyweight` (reps/seconds, `inc`); deload weeks give 20% fewer reps (not below range bottom). RIR chips hidden only for `rest:0` items (bike, run).
- Poses added for all new exercises (`POSES`, `CAPS`); new prop `box` (bench for dips); `CYC` set lists cyclic animations (bike, farmer, mountain climber, run).
- Fitness test card on Today (cali mode only), due every 28 days: push-ups/2 min, sit-ups/2 min, max pull-ups, 3.2 km run (mm:ss, Persian digits accepted, stored in seconds). `S.tests[]` ({date,pu,su,pull,run}); deltas vs first test; approximate old APFT male standards (min/max) by age bracket from `profile.age` in `ptStd()`. History shows a test log and a "rep progress" card for bodyweight exercises.

## Progression rules (in `suggest()`)
- Each exercise has a rep range. All sets at top of range → add `inc` kg (2.5 DB / 5 barbell & machines). Two sets below bottom → subtract.
- RIR ("در توان", 0/1/2/3+) per set: all 3+ → add weight even if reps not at top; two sets at 0 and reps low → reduce.
- Deload weeks 4, 8, 12 (counted from first session date): suggestions ×0.9, rounded to 2.5. Banner on Today + Live.
- Bodyweight/timed exercises progress by reps/seconds (`inc`).
- Warm-up sets auto-suggested at 50%×8 and 75%×4 of working weight.
- Plate calculator for barbell exercises (bar 20, lying triceps bar 10). Plates: 20/15/10/5/2.5/1.25.

## Chest and arm measurements (v28)
`measures[]` entries may carry `chest` and `arm` (flexed right biceps), monthly. Body tab: inputs, a measuring guide (`<details>`), a stat row with change since the first entry (green when chest/arm go up), and a second chart (`chart(ms,'chest','arm')`). Any single field can be saved alone (weight no longer required; missing fields carry over from the same date).

## Protein tracker (v25)
Top card of the food tab: grams only, separate from the food log. `PROT` defaults (egg 6, chicken palm 30, red meat 26, fish 25, half tuna can 15, kubide skewer 15, yogurt 6, strained yogurt 15, milk 8, cheese 5, legumes 9, whey scoop 24) + custom grams. Stored in `nutrition[date].prot[{t,id?,g}]`. Target `protTarget()` = `settings.protTarget` or 1.6 g/kg of the latest weight rounded to 5. 7-day bars (`.pweek`, tap = that day). Today tab shows a protein pill.

## Fitamin tutorial links (v26)
`FIT[id]` = list of [slug, label?] for pages under https://fitamin.ir/mag/movement/<slug>/ (video + steps). `fitLinks(id)` renders «ویدیو آموزشی» buttons (open in a new tab) in the library detail and in the live workout under the photo. Links only: fitamin's videos/images are copyrighted and must not be copied into the repo. Slugs were taken from fitamin's movement sitemaps (movement-sitemap1..5.xml) on 2026-12-16. No page exists for: deadbug, deadhang, farmer, pull-up/chin-up variants, hollow, air squat, bodyweight lunge, crunch (plain), run, bike. Squat has two links (barbell, Smith) because the user squats on a Smith machine.

## Session time/date fix (v25)
`lv.last` = time of the last logged set. `liveMin()` stops counting 20 min after it (forgot to tap finish), cap 240. Session date = `isoOf(lv.start)`, not the finish day. Live view warns when a session has been open > 3 h. `fixMin()` repairs old sessions with min > 300 (≈2.5 min per set).

## Food log (v13)
Tap-to-log with household units, no calorie counting in the UI. `FOODS` catalog (~45 Persian home foods: name, unit, category, step 0.5 for rice/tuna/baguette, hidden rough kcal/protein per unit used only in export). Tapping an item adds one unit at the current time; same item tapped again within 10 min merges into the previous entry. Category chips (default "پرتکرار" = top 12 used in last 30 days, padded from `FOOD_DEFAULT`). Free-text entries still possible. Stored in `nutrition[date].meals[{t,id,q}|{t,txt}]`; legacy `log[]` is migrated into `meals` in `load()`. Checklist kept but collapsed under a `<details>`. `foodDate` (null = today) selects the day being edited: day arrows in the food header, the week strip, and the 6-week calendar in History are all `data-fday` buttons (past and future allowed); entries added to another day get time 12:00. Custom foods: the free-text box creates a reusable item in `S.foods[c_<id>]={n,u,c:'custom'}` ("name، unit", unit defaults to عدد), shown under the «سفارشی» chip with a ✕ to remove it from the list (past entries keep rendering via `FD(id)`, which resolves built-in or custom ids). Custom items have no kcal/protein in the export.
Monthly export (food tab, bottom card): Jalali month picker → CSV (UTF-8 BOM, one row per entry: jalali/gregorian date, weekday, time, meal slot from time, food, qty, unit, category, ~kcal, ~protein, gym session/activity that day, weight if measured, flags, checklist ✓/✗). `foodExport()` uses Web Share with a File on iOS, download fallback, or clipboard copy. Send the file to Claude at month end for review.

## Winter theme (v30, 2026-12-27)
Fourth theme option `winter` («زمستان») in Settings → تم, applied as `data-theme="winter"`: night navy `--bg #0a1220`, ice-blue accent `#8fd8ff` with dark text, `--swim` moved to lavender so it stays distinct from the accent. Decoration only, all scoped to `:root[data-theme="winter"]` in the «v30 Winter» block at the end of `<style>`: slow CSS snowfall behind the cards (`body::before`, off under reduced motion), a snowflake after the page title, and a white "snow cap" + faint snowflake on the hero tile. One-time switch in `load()`: `settings.winter26` unset → theme becomes `winter` (user can change it back; do not put `winter26` in `DEFAULT.settings`). To retire the season: remove that line or add a new flag that sets the theme back to `dark`. Checked with headless Chrome at 375x812 (Today + live workout, no page errors).

## Design (v27 Metro, on v26 colors)
Windows 8 / Metro language, colors unchanged: every radius 0 (global `!important`), no blur, no shadows, solid flat cards (`--solid`), large light-weight headings (h2 22px/400, page title 30px/400 with no capsule), 2 px outlined secondary buttons, solid accent primary, filled pills, tile grids with labels at the bottom, tab bar with a solid accent tile for the active tab, the «جلسهٔ بعدی» card is a full accent tile (`.card.hero`). Page entrance: `main.enter .view>*` slide-in, toggled in `render()` only when the view changes. The block lives at the end of `<style>` («v27 Metro»).

## Warm-up rows (v27)
Live workout: the first two weighted, non-finisher exercises of a session get two warm-up rows («گ۱», «گ۲») in the same set-row layout (dashed, amber label), at 50%×8 and 75%×4 of set 1's weight (`ensureWarm`, auto-recomputed until edited or done). Every row (warm-up or working) unlocks only when all rows above are done (`rowsBeforeDone`); locked rows show 🔒. Warm-ups trigger a 45 s rest and are NOT saved to history. Old `.warm` checklist removed.

## Design (v26 Graphite + Lime)
Tokens replaced: dark `--bg #0d0e0c`, accent lime `#c6f24e` with dark text (`--accent-fg #10120c`); light `--bg #f4f3ee`, accent olive `#3f7d0a`. Override block at the end of `<style>`: cards 16 px radius, no gradient rim, solid lime primary buttons/chips, capsule pills, lime title badge in the header, tab bar uses a lime top indicator instead of a pill. Older notes below describe the base layer.

## Design (v13 Liquid Glass, v22 azure)
v22 accent: `--accent:#4f8dff` + `--accent2:#7c6cff` (light: #1f5fe0 / #5b47e0), `--accent-fg` white; primary buttons and active chips use a 135° accent→accent2 gradient; active tab is an accent-tinted pill; progress bar accent→good gradient; blobs cool (azure/teal/violet); `--good` mint #4ad6a3, `--warn` amber #ffb454 (semantic only), `--bad` #ff6b7a. The old amber accent is gone everywhere. v23: radii flattened — cards/panels/inputs/thumbs 8 px, buttons/tabs/toast/segments 6 px, pills/chips/RIR/seg buttons 4 px; nothing is a capsule any more except the small custom-food delete dot (50%).

Translucent layered surfaces over a soft colored backdrop (3 radial blobs on `body`). `.card`, `nav.tabs`, `.toast`, header capsules use `backdrop-filter` (`--blur`) + inset top highlight (`--hl`) + a gradient specular rim (`.card::before` with mask-composite). Header floats; the tab bar is `position:fixed` full-width at the bottom edge (top border only, padding-bottom = safe-area inset, like a native iOS tab bar) (`main` has top/bottom padding for them); the header has a progressive blur via `mask-image`. Controls are capsules; inputs/steppers/segments sit in `--well` with `--lined` borders. `prefers-reduced-transparency` falls back to `--solid`. Tokens: `--surface`/`--surface2` are now rgba, so inline styles that reference them stay translucent automatically.

## Nutrition (simple rules, no counting)
13-item daily checklist, tri-state (✓ / ✗ / blank), "good day" = 9+. Day flags: migraine, severe hunger, ate out. Free-text food log per day for later review. History tab shows 28-day adherence % per item (lowest first) and migraine vs adherence averages.

Core four: protein every meal (2 eggs breakfast, palm-size lunch/dinner); eat protein+veg first, rice/bread last, stop at "not hungry" (lunch ≤ 1 heaped spoon rice, dinner ½ baguette); halve oil/butter; water 2–2.5 L. Meals ≤ 4 h apart, mandatory pre-gym snack 12:30 (banana/2 dates + yogurt or milk), main lunch after gym ~15:30–16:00. Keep 2 dates/day (migraine prevention). Keep tea count constant. Carb reduction stepwise: week 1 only plate order + protein; from week 2 rice to one spoon.

Targets: 0.4–0.6 kg/week; weigh weekly (same day, fasted), waist/abdomen every 2 weeks (Today tab shows a due-date card). Two weeks no change → half a spoon less rice; faster than 0.8/week → add a bread or fruit. Migraine ↑ → add protein snack, restore rice.

## App structure (index.html)
- CSS tokens at top; dark-first, light via `data-theme`; fonts Vazirmatn (default), Sahel, Shabnam embedded as base64 @font-face; switch in Settings. Theme setting dark/light/system.
- State `S`: `profile{height,age}`, `settings{sound,wake,restScale,font,theme,mode}`, `tests[]`, `measures[]`, `sessions[]` (each: date, w, short, min, vol, ex[{id,rating,sets[{w,r,rir,done}]}], note), `activities[]` ({date,type: swim|tennis|ride|rest}), `nutrition{date:{itemKey:true|false|null, migraine, hungry, cheat, log[{t,txt}]}}`, `live` (in-progress workout, survives reload).
- Tabs: today, lib (exercise library + detail), food, body (measures + chart), hist (calendar, muscle sets/week, PRs + e1RM, nutrition adherence, food log review, sessions), set.
- Exercise demos (v19): real-person photos, two phases per exercise, in `img/<id>_0.jpg` / `img/<id>_1.jpg` (720 px, ~40 KB each; public domain, from github.com/yuhonas/free-exercise-db — the `PHOTO` set in index.html lists ids that have photos, mapping chosen by hand). `animBox(id)` renders `.anim.real` with a crossfading `.photo` pair (3.2 s cycle, 1.6 s for `CYC`) and the caption strip under the photo; `figThumb(id)` uses `_0.jpg` in the library list. `sw.js` precaches all of `img/` (`IMGS`, allSettled so one missing file doesn't break install). Five ids have no photo in the DB and fall back to the drawn figure: burpee, hollow, pikepushup, deadhang, kneeraise.
- Drawn figure fallback (v18 restyle): `POSES[id]=[poseA,poseB]`, forward-kinematics renderer (`fk`, `drawPose`), `CAPS` captions per phase. Props: bar, db, kb, barhip, cable, cableup, barup, bike, box; benches 1/2/3. Figure is drawn as outlined capsules (`chainSeg`: ink silhouette first, then fills — `limbLeg`/`limbArm`) so overlapping limbs stay separable; back limbs darker skin; neck, outlined torso with shaded back half, floor shadow ellipse. `fitView(svg)` runs once per svg (`data-fit`), takes the union bbox of frames 0/0.5/1 and sets a per-exercise `viewBox` so the figure fills the panel (aspect 1.12 in `.anim`, 1 in `.thumb`). Caption lives OUTSIDE the svg: `animBox(id)` wraps `figSVG` in `.anim` with a `.figcap` pill and a 2-dot phase indicator `.figph`; `animateAll` updates them. Thumbs use bare `figSVG`. Panel is a light studio backdrop in both themes (`--figbg/--figbg2/--figline/--ink`), like BetterMe-style exercise demos.
- Live workout: stepper rows (−/+ weight and reps, prefilled from suggestion/last session, weight copies down from set 1), RIR chips after a set is logged, PR toast and badge, rest timer (ring + beep + ±15 s), hold timer for timed exercises, warm-up checklist on first exercise, "machine busy" swap to `alt`, per-exercise satisfaction rating 1–5.
- Render keeps scroll position unless the view changed. `touch-action: manipulation` everywhere; all inputs ≥ 16 px to stop iOS zoom.
- Service worker: cache-first with background refresh.

## Version log
v1 stick figures · v2 human figures, Vazirmatn, icons, ratings, bike commute · v3 plate calc, warm-ups, PR/volume, RIR, muscle sets, deload · v4 font switcher · v5 theme · v6 stepper set rows · v7 nutrition tab · v8 tri-state checklist, flags, adherence history · v9 food log · v10 keep scroll · v11 no double-tap zoom, hold timer, finishers, warm-up in session, Today reorder · v12 no input zoom, measurement reminder, weight-only entries · v13 tap-to-log food with household units + monthly CSV export, Liquid Glass restyle · v14 edit any day's food from the calendar / week strip · v15 custom foods become reusable items, tab bar flush to bottom edge · v16 switchable military-calisthenics program + 4-week fitness test · v17 pull-up ladder as a main movement in C; `EX[id].start` seeds the first-session rep placeholder · v18 readable exercise animation: outlined figure, auto-fit framing, light panel, caption pill outside the svg · v19 real-person demo photos (free-exercise-db) with crossfade; drawn figure only as fallback · v20 4th weekly home calisthenics session in the gym rotation (`settings.home`) · v25 totals for barbell + dumbbell, hypertrophy program update (leg curl, lateral raise), protein tracker, session time/date fix · v26 Graphite + Lime theme, fitamin.ir tutorial links · v27 Metro redesign, warm-up rows with sequential set unlocking · v28 chest and arm measurements.

## Ideas not done (deliberately)
Calendar reminders (.ics), progress photos, Apple Watch, social features, 12-week block periodization beyond deload weeks, Peyda font (couldn't fetch).
