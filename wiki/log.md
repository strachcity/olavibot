# Log

Append-only. Newest at the bottom. Header format: `## [YYYY-MM-DD] type | title`

---

## [2026-09-21] model | Repo created
Migrated from claude.ai project "STRAVA x CLAUDE". Training model v1, athlete profile,
observations and three evidence references seeded from a conversation covering three years
of Strava data, the Drive gym log, the ChatGPT coaching history and two research passes.
Current state at migration [data]: ~19km/week over 3 runs, 1 gym session, restarting after
Sydney Marathon and the July Achilles flare. Phase A not yet formally started.

## [2026-09-21] model | Schema fixes before first use
Renamed fitness-brain → olavibot throughout. Eight changes to the schema, all reviewable as
one diff:

- **Log entries are now parseable.** `run`/`gym`/`rest` entries carry a fenced yaml metrics
  block. Block reviews asked for adherence %, enjoyment average and beyond-plan count, which
  free prose can't give without estimating — and an estimate tagged `[data]` is the exact
  failure this repo exists to prevent. `scripts/log-metrics.py` reads them.
- **`wiki/tests.md` added.** §12 defined ten tests with nowhere to record them. Protocols plus
  a results table. Baseline still pending.
- **`wiki/strava-history.md` added.** Five years of Strava is too expensive to re-derive per
  session, so the compiled view is filed. Derived, regenerated, never hand-edited. Structured
  to test the grey-zone hypothesis in observations.md.
- **§9 de-rotted.** "Currently ~19km/week" removed from training-model.md — current state
  belongs to the active block. Same for "Foundations (now → ~6 weeks)".
- **Append-only contradiction fixed.** review-training said to edit the next-morning Achilles
  score "in place" while the log claimed append-only. Now stated explicitly: resolving a
  `pending` field is the one permitted edit.
- **Reactive gates aligned to the evidence page.** Level 1–2 said <3/10; evidence-gym-pool.md
  says daily-life pain ≤2/10 admits him to reactive work, and ≤3/10 is the in-session hopping
  ceiling. Two different thresholds, now separated.
- **Strava fallback** added to all three skills — plan from the log and say the data is stale,
  rather than stalling.
- **Two operations added:** test day (review-training Mode 3) and "say where things stand".

Also promoted the undiagnosed Achilles to the top of §13. Mid-portion vs insertional changes
the loading prescription, and the whole calf plan assumes mid-portion on the strength of
`[stated]` symptom location.

No training decisions changed. `[data]`: none of the above is new information about Jack.

## [2026-09-21] model | Trimmed the schema back
Correction to the entry above: `scripts/log-metrics.py` has been removed. A 150-line script
to total a log with two entries in it was overbuilt — the LLM-wiki pattern is to keep only the
essentials and grow through use. Block reviews count the yaml metrics blocks directly; if that
becomes painful once there's a block's worth of entries, write the script then.

Also cut back: `wiki/tests.md` from a full protocol spec to the gates plus a results table
(protocol detail gets added as tests actually get run), and `review-training` Mode 3 from a
section to a paragraph. The yaml metrics block stays — retrofitting it across a few hundred
entries later is the expensive version.

## [2026-09-21] ingest | Gym log and seven years of Strava
Two sources landed. `raw/history/gym-log-to-2026-09.md` (from Gym_Log.docx) and the full
Strava record, compiled to `wiki/strava-history.md` with row data in `raw/history/`.

Strava covers **Aug 2019 → 21 Sep 2026**: 802 runs, 188 gym sessions. Seven years, not three.

Every race and PB in `athlete.md` reconciles exactly against Strava — Valencia 3:24:44,
Paris 3:27:04, Florence 3:13:20, Sydney 3:42:04, the three backyards, the 5k/10k/HM marks.
The Florence long-run ladder (24 → 30.6 → 26 → 34km) matches to the kilometre. An independent
check: Strava's own "bringing up 2k km for the year" note on 15 Dec 2024 against a computed
2024 total of 2076km.

Headline result — **the grey-zone hypothesis is confirmed and larger than estimated**. Share of
training time at 4:45–5:15/km: 26% (2023) → 28% (2024) → **56% (2025) → 54% (2026)**. But it
displaced quality, not easy running: hard work (<4:45) fell 35% → 10% across the same period
while easy (≥5:30) stayed flat at 16–21%. See `strava-history.md`.

Contradictions found against `athlete.md` and `observations.md` are **flagged, not resolved** —
awaiting Jack. Listed in the handover for this session; nothing in those pages edited yet.

## [2026-09-21] model | Six contradictions worked through with Jack
Resolved one at a time. Three of my six flags were wrong — my error, not the wiki's — from
comparing the wrong time windows. Recorded here so the mistakes don't get re-made.

1. **Run frequency — no contradiction.** I compared an 8-week average against a one-week
   snapshot. "~19km/wk over 3 runs" is accurate for the migration week. Added the weekly shape
   to `strava-history.md` instead: that week follows seven averaging 1.6 runs, so Phase A is
   re-establishing 3 runs, not building from them.
2. **Calf history — corrected and downgraded.** Was "never directly trained until Aug 2026
   `[data: gym log]`". The log's own Olavi notes have calf and tibialis work on 9 May 2026,
   and exercise-level records only start Jan 2026 — so earlier years are unknown, not empty.
   Jack: the Florence block included a lot of plyometric work that was never written down.
   **Also `[stated]`: the Achilles is a recent post-ultra episode, not a historical condition.**
   Data agrees — volume rose 164 → 280km/month Jan–May 2026 with no sign of management, and
   the Dec 2025 "heel > ankle pain" run was followed by 13 more runs that month. Cascaded into
   `training-model.md` §2 and §13; dropped the "9+ months recurrent" framing.
3. **Florence gym — corrected.** Was "2×/wk for ~14 weeks"; Strava says 22 sessions over
   14.9 weeks = 1.48/wk. Fixed in `athlete.md` and in the Confirmed line in `observations.md`
   that cited it. "Clustered" dropped — only three 21-day gaps in three years.
4. **Flare hypothesis — rewritten.** My earlier claim that volume fell into the flare was a
   monthly-bucketing artefact. Weekly: 1 → 3 → 4 → 6 → 7 runs/wk and 6 → 43.5km/wk in four
   weeks. But intensity fell to 0% hard in both peak weeks. Jack's framing: this was backyard
   recovery, not a training build. Points at a gap — the model has no post-ultra return
   protocol.
5. **Squat — corrected** to 100kg × 2 (8 Aug). The 12 Aug single was stopped with reps in
   reserve, so no lift has a tested max and every `%1RM` prescription is an estimate. Rest of
   the strength table verified correct against the log.
6. **Shoulder surgery, spring 2022 — added.** Was missing entirely. 48-day layoff, rehab still
   logged Oct 2023, explains 2022 being the lowest-volume year. Non-limiting now.

Still open: the grey-zone hypothesis in `observations.md` is unchanged pending Jack's call on
promoting it.

## [2026-09-21] model | Grey-zone hypothesis confirmed and rewritten
Jack confirmed it explicitly, with the mechanism: after Florence he was finishing his MPA,
running went open-ended and purely for enjoyment, quality sessions stopped entirely and
everything slipped from there `[stated]`.

Quarterly data puts the inflection exactly at Florence (24 Nov 2024). Hard running <4:45/km:
2024Q4 42.9% → 2025Q1 17.5% → 2025Q2 9.3%, and it never recovers. Grey 4:45–5:15 over the
same quarters: 20.5% → 48.2% → 59.9% `[data: Strava]`. The shape corroborates the mechanism —
before Florence the fast runs are repeated 10km+ threshold efforts; after it, nearly every run
under 4:30/km is a 5–6km one-off. Sessions became efforts.

Three lines added to Confirmed: the finding itself; that the grey zone replaced **quality, not
easy** (easy has never exceeded a third of training time in any year, so §5's ~80% target has
never once been met); and that both PBs came *after* quality stopped, so form lagged the slip
by about six months.

**Refuted:** the original wording, "grey-zone running capped volume in 2025–26". Volume fell
only 37.9 → 30.6 km/wk (19%) while hard running fell 43% → 9%. It was never a volume story.

Quarterly table added to `strava-history.md`. §2 weak-link entry updated with the numbers.

## [2026-09-21] ingest | ChatGPT coaching conversation
`raw/history/chatgpt-coaching-2025-2026.md`. An excerpt, 25 May – 30 Jul 2026; Jack says the
conversation began Oct 2025 but that part isn't included. Decisions made on the evidence rather
than referred back, at Jack's instruction.

**Verified contemporaneous.** The timestamps carry days of the week, which fixes all three to
2026 (25 May, 19 Jul, 30 Jul are Mon/Sun/Thu in 2026, not 2025). Strava corroborates the 19 Jul
entry exactly: flare 13 Jul, a 5,754m run on Friday 17 Jul (ChatGPT says "5.7 km"), an 83-minute
gym session on the Saturday, and on the Sunday a 6.0km run at 5:19/km — the "20–30 minutes easy"
it prescribed.

**The significant finding: "consistent with mid-portion" was never Jack's claim.** It was tagged
`[stated]` in `athlete.md`. The source is one line of ChatGPT's on 30 Jul 2026 — *"which fits
more with the mid-portion of the tendon than the point where it inserts into the bone"*.
Re-tagged `[inferred]` with the origin quoted. This matters because §6's entire calf and
reactive prescription assumes mid-portion, and mid-portion and insertional take different
loading `[W]`. §13 rewritten to say so plainly: **the highest-stakes unverified claim in the
wiki, and it came from an AI.**

Also from the heel question, 30 Jul: ChatGPT raised **Haglund's deformity** and asked three
narrowing questions plus photos. **None were answered** — the conversation ends there. Those
three answers are most of what separates normal anatomy from Haglund's. Now recorded as
outstanding rather than lost.

**Two rules in the model turn out to be ChatGPT's, not ours**, and are now attributed: "your
biggest training risk isn't laziness, it's enthusiasm" (§3, and the Confirmed observation), and
"report capacity, not symptoms" (§3 and `review-training`). Both stand — the gym log produced
three fresh instances of the enthusiasm pattern inside one taper week — but the wiki was
presenting borrowed insight as its own.

**Corroborations.** "I'm injury free", 25 May 2026, six days before the backyard — independent
support for the Achilles being a recent episode. Height and weight sourced: 5'7", 75kg, same
date (Strava profile reads 73kg; unreconciled, and `tests.md` uses bodyweight for the calf
ratio). The over-enthusiasm examples now carry dates and Strava verification. The refuted
"never done a classic marathon block" claim traced to its exact origin, ChatGPT 19 Jul 2026.

**Not changed, deliberately.** The provenance table defines `[inferred]` as "Claude's
interpretation", and I have used it for another AI's. Widening that definition is a schema
change, and the schema says change only when Jack agrees. Flagged, not done.

## [2026-09-21] ingest | Two research reports and the references quality accounting
`raw/research/01-achilles-and-endurance-structure.md`, `02-gym-pool-review.md`,
`references.md`. The last of the four sources SETUP.md originally asked for. Jack: Norwegian
Method (Marius Bakken) material to follow separately — nothing about it added here, since none
of it has landed.

**The wiki pages were already accurately compiled from these reports** — spot-checked all
three `wiki/references/*.md` pages against the raw text; no disagreements found. So this ingest
is mostly refinement and one real correction, not reconciliation.

**Real error found and fixed** — `training-model.md` §6's reactive-progression table used
daily-life pain to gate every level (1: >2/10, 2: ≤2/10). Wrong. Per the source (Sancho 2019),
daily-life pain ≤2/10 is a single entry gate before the whole progression; movement between
Levels 1–4 is then gated by pain from *that level's own exercise*, not daily-life pain. Fixed,
with the correction noted in place rather than silently changed, since this table decides how
hard plyometric work gets introduced to a tendon that flared four months ago.

**Sourcing-quality caveat added to all three evidence pages**, from `references.md`: only 9
citations across both reports have a working link, 4 of those are commercial or coaching
blogs, and everything else was named without one and never independently checked. The
`[evidence: W]` grades reflect the research tool's own confidence, not outside appraisal. This
doesn't invalidate anything — the physiology is standard and the named studies are real — but
it changes how much weight a `[W]` tag should carry on its own.

**Refinements folded in** (precise numbers replacing the vaguer versions already in the wiki):
Zanini's exact durability figures (4.7%→2.1% economy decay, not "halved") and full protocol;
Sancho's exact isometric dose (3×/day, 5×45s) and the 0.95×BW detail behind the calf-injury
marker; Deane's exact percentages (12.2%, 3.8%, 9.0%); Arellano's exact arm-swing costs
(3/9/13% by condition); Komi's ~12.5×BW figure flagged as a single-subject max, not a mean;
LT1/LT2 as distinct threshold landmarks; collagen synthesis timing (~37–78h) behind the
48–72h recovery rule; the single-session-spike evidence noted as independently corroborated by
Jack's own Strava data (backyard ×2.8, Sydney ×5.7); a caveat that marathon PBs are Strava
moving time, which flatters chip time.

**One note on scope, not changed:** the Achilles evidence page's "9+ months persistent
presentation" line is general evidence and stays as written — but a note was added that it was
originally applied to Jack's own case based on partial data, and the fuller picture (confirmed
with Jack) is a single recent episode, not a multi-year condition. The general evidence isn't
wrong; it just may not be the evidence that applies here.

## [2026-09-21] ingest | Norwegian Method / double threshold — answered, not applied
Jack asked how five sources (four Bakken articles, the Norwegian Singles PDF) supplement the
model. Saved to `raw/research/norwegian-method/`, compiled to
`wiki/references/evidence-norwegian-method.md`.

**Sourcing is weak and stated as such up front.** Almost entirely one person's first-person
account of his own training and coaching over 25 years, not a literature review. Two real
citations inside it: Kjøsen Talsnes et al. 2024 (Frontiers in Physiology, n=14, real) and
Casado & Bakken 2023 (a review Bakken co-authored, PubMed 36900796). Everything else —
including the "Golden Zone" lactate figures and the muscle-tone model — is anecdote.

**Flagged prominently: Bakken's central proof chain is disputed.** He credits himself with
shaping the Ingebrigtsen system; in 2025 he quotes Gjert Ingebrigtsen's sworn court testimony
denying this outright ("mine and only mine... no one has influenced it"). Neither side
verified here. Every "this is why the Ingebrigtsens are so good" line in the source should be
read as contested.

**What applies:** the core mechanism — controlled sub-threshold repeats with jog recoveries,
bounded by an effort ceiling — is a genuinely useful reframe of the grey-zone problem already
in `observations.md`: the fix isn't harder or slower, it's *structured* rather than continuous
at an undefined pace. The Norwegian Singles guide's progression method (change one run, hold
time flat, don't add a second workout until repeated weeks show recovery) closely matches
Phase A's approach already, with clearer checks worth borrowing.

**What doesn't apply, and the sources say so themselves:** double threshold. Every population
it's built for races 5k–10k at 150–220 km/wk. Bakken himself excludes the marathon from the
tight interval form ("you definitely need more continuous work"); the Singles guide says
directly that double threshold "is not a default solution" for ultras. Both of Jack's targets
are the two events these sources exclude.

**Not applied to `training-model.md`.** Whether to rewrite §5's threshold prescription in the
Singles style (controlled reps, effort ceiling, talk-test cross-check) is flagged as an open
question for Jack — a design change, not a factual correction, so it needs his say-so first.

## [2026-09-21] model | Norwegian Method integrated, kept small
Jack: integrate the research, don't over-engineer, delete anything not needed or repeated.

**Applied to `training-model.md` §5** — two changes, both operational, neither a rewrite:
- The threshold prescription now states the effort ceiling explicitly (talk test, finish with
  one more rep in reserve, don't chase pace/HR against what breath says) and names *structure*
  — controlled reps with jog recoveries, not continuous running — as what actually separates a
  threshold session from grey-zone running. Same rep scheme as before, same 3:24→3:11 evidence
  line kept.
- Double threshold added as a considered-and-rejected line, so it doesn't get re-proposed
  later: built for 150–220km/wk racing 5k–10k, both of Jack's targets are events its own
  source explicitly excludes.

**Cut from `wiki/references/evidence-norwegian-method.md`** — 127 lines to 43. Removed: the
NTNU split-session study (real finding, but scoped to splitting one day's volume, and Jack
doesn't run enough threshold volume to have anything to split — filed as not applicable, then
cut rather than kept as unused padding), the muscle-tone/elasticity model (H-grade speculation,
nothing built on it), and the Radcliffe corroboration paragraph (restated what
`evidence-endurance-structure.md` already says — pure repetition). Kept: the sourcing caveat,
the Ingebrigtsen dispute, the population mismatch, and the two things actually applied or
decided against.

Nothing added to `observations.md` — the grey-zone diagnosis lives there already; the fix
belongs in `training-model.md` where prescriptions live, not duplicated across both.

## [2026-09-21] block | Foundations planned
`wiki/blocks/2026-09-foundations.md`. 6 weeks, 21 Sep → 1 Nov, Phase A. Treated as already
underway since Sydney marathon — entry state drawn from Strava/gym data, not a blank start.
No threshold this block (Phase A default). Baseline testing deliberately deferred to week 6
per Jack — too soon post-marathon/post-Achilles to test to a real max now.

One variable: the squat and deadlift anchor rotates variant week to week (back/front squat,
conventional/trap-bar deadlift) to find what works empirically, rather than fixing one up
front — the reason `training-model.md` §4/§6 were amended earlier today. Winner gets fixed
at block review. Copenhagen plank is the block's one new lift.

## [2026-09-21] model | Upper body bumped to twice a week, gym sessions relisted
Jack: sessions looked thin next to his usual ~5 exercises, and upper body needs more work.
Fixed two things. Upper push and pull now run once per session (2×/week each) instead of
once a week total — `training-model.md` §6 Tier 2 **[stated, 2026-09-21]**. Session A gains
a push movement to match. Also rewrote both sessions in `blocks/2026-09-foundations.md` as
plain numbered lists instead of a superset table, so the exercise count is visible — 6 things
a session either way, not counting warm-up/cool-down.

## [2026-09-21] model | Every run gets a distance and pace, standing rule
Jack: "all easy" isn't good enough — every run needs how far, what pace, and what's different
between the runs in a week. Not a one-off fix: added it to `plan-training` and
`programme-session` skills so all future plans, block or single-session, name distance and
pace per run rather than a weekly total. Rewrote `blocks/2026-09-foundations.md`'s Running
section run-by-run against the existing easy pace band (5:30–6:00/km, `training-model.md`
§4) — no new evidence, just the existing rule applied properly.

Also widened the block's Emphasis: Jack wants Foundations read as a test of commitment,
schedule and routine too, not just the anchor/upper-body physical changes — what he actually
does or adds beyond the plan is data for block review, not noise `[stated, 2026-09-21]`.

## [2026-09-21] model | Stop asking RPE/enjoyment/Achilles per run
Jack won't answer a 3-question checklist for every standard run — flagged as never going to
happen. Fixed `review-training`: a run logs straight from Strava, subjective fields omitted
unless he volunteers them or flags a concern. That's what "omit what you don't have" already
meant; the skill was asking anyway. Gym still needs his own words (Strava has no exercise
detail) but takes what he gives rather than running the checklist after it.

## [2026-09-21] run | Easy — Foundations wk1
```yaml
planned: yes
duration_min: 40
distance_km: 6.92
avg_pace: 5:50
run_type: easy
relative_effort: 27
```
- Planned: Week 1 easy run, 5–6km @ 5:30–6:00/km (`blocks/2026-09-foundations.md`)
- Done: 6.92km, 40:24 moving, avg pace 5:50/km, avg HR 140 (max 157), 75m elevation
  `[data, Strava activity 20270813370]`
- Beyond plan: none — distance and pace both land inside the plan
- Review: On target for week 1. Pace sits at the slow end of the easy band, right where it
  should for a rebuild week.

## [2026-09-21] block | Weekly schedule added, Foundations wk1
Jack wants the day-by-day table committed as the actual plan each week, not left in chat —
that's the only way to log what he does against what was intended, and he expects to shift
days around while finding a routine that works. Added `## Weekly schedule` to
`blocks/2026-09-foundations.md`: current week only, replaced week to week, past weeks read
from `log.md` instead. `plan-training` updated to match — ask the week's constraints first,
write the table into the block file, don't leave it in chat.

Week 1 constraint: busy Wed/Fri evenings, so gym moved to Tue/Thu and the long run/easy run
pushed to the weekend — leaves Sat/Sun as back-to-back running days, flagged as a side-effect
of the constraint, not deliberate.

Also noted: a run can split around a gym session (run there, lift, run back) or get longer —
no format change needed, each leg just logs as its own entry on the same date.

## [2026-09-21] model | Stop asking gym/time/Achilles before a session
Jack won't answer a pre-session checklist either — same pattern as the earlier run-logging
fix. Fixed `programme-session`: gym, time and Achilles status now default from the active
block and session shape rather than being asked, with the default stated in the intro line.
Take what he volunteers; a flagged concern after the fact is a `review-training` correction,
not a re-ask.

## [2026-09-22] gym | Session A — Foundations wk1 (flat gym)
```yaml
planned: yes
achilles_next_am: 1
beyond_plan: none
duration_min: 81
gym: flat
session: A
relative_effort: 12
```
- Planned: Back squat ramp-up (bar×10 → 50×8 → 65×5 → 75×3) then working sets 3×5 @~80kg RPE7 (flex to 85kg if 80kg felt like RPE6), Bulgarian split squat + Pallof press superset, hip-flexion + pull superset, DB shoulder press 3×10 @14kg, cool-down.
- Done: Back squat bar×10 → 50×8 → 65×5 → 75×3 → working 3×5 @80kg. Bulgarian split squat 3×8/leg @14kg DB each hand. Pallof press 3×10/side @9.1kg (20lb) cable. Weighted march 3×30s/leg @16kg DB (swapped for banded march — no bands at flat gym). Single-arm DB row 3×8/side @18kg (swapped for lat pulldown — flat gym has none). DB shoulder press 3×10 @14kg standing, last set nearly failed on the left arm. `[stated]`
  Strava: 81:07 elapsed, avg HR 97 (max 148), relative effort 12, no exercise sets recorded `[data, Strava activity 20286596155]`
- Beyond plan: none — flat-gym equipment swaps only (march→weighted, pulldown→single-arm row), no added load or volume.
- Capacity: not reported.
- Review: Squat and split squat both executed exactly as planned despite pre-existing groin DOMS — tolerated throughout, no sharp or pulling pain reported. Jack's own read on the split squat: it's the hardest exercise in the session, in a way he considers productive rather than just unpleasant. Shoulder press at 14kg standing is now at or near true failure (left arm, last set) — next time either seat it or drop to 12kg for reps in reserve. `duration_min` (81) includes a post-session walk taken on the same watch activity, so it overstates actual gym time — don't read it as a clean session duration. Jack asked for session plans to include the reasoning/evidence behind exercise choices going forward, not just the prescription — noted for `programme-session` from the next session on.

## [2026-09-22] model | Gym sessions not interrogated either, session plans explain their reasoning
Jack won't answer a post-session checklist for gym any more than for runs `[stated, 2026-09-22]`.
`review-training` now says so explicitly: take what he volunteers, omit missing fields from the
yaml, "not reported" on the prose line. The "Always: ask about capacity" line became "note it
when he mentions it", since it contradicted the rule. Also written down: sessions narrated in
claude.ai are the normal workflow (Claude Code checks and commits the pasted draft); the
Planned line keeps the plan's stages; forced equipment swaps count as planned, not beyond plan
(as the 2026-09-22 gym entry already did); `duration_min` is the watch's session total, with
anything extra flagged in the Review line.

`programme-session` now gives a one-phrase Why per row — training-model section, or reference
with grade — as a table column rather than prose `[stated, 2026-09-22]`. The old "don't pad
sessions with evidence" rule narrowed to "fuller evidence only when asked".

## [2026-09-23] review | Achilles next-AM after Session A (22 Sep)
`achilles_next_am` on the 2026-09-22 gym entry resolved from `pending` to 1. Woke feeling
sensitive, 1/10, okay, not stiff `[stated, 2026-09-23]`. Inside the Achilles rules — no
first-steps stiffness, which is the signal that matters. One morning, no trend yet. Session B
on Thursday stands as planned.

## [2026-09-23] model | Weekly schedules kept, not replaced
Agreed with Jack `[stated, 2026-09-23]`: each week's schedule table now stays in the block file,
added below the previous week rather than replacing it. Without the plan, a past week can only
show what was done, never what was missed — and adherence is what Foundations is testing.
`plan-training` and the Foundations block's schedule intro updated to match. Also added the
Foundations block to `wiki/index.md`, which it was missing.

## [2026-09-23] model | Session logs committed straight to main
Jack asked for session log entries to go directly to `main` `[stated, 2026-09-23]`, so they
show up on the dashboard without a PR to merge. Scope is narrow: commits that only append
`run`/`gym`/`rest`/`test` entries or fill a `pending` field. Everything else still goes through
a branch. Written into `CLAUDE.md` → Commits.

## [2026-09-23] rest | Rest day — Foundations wk1
```yaml
planned: yes
achilles_next_am: 1
beyond_plan: none
```
- Planned: Rest (Wednesday evening busy), per week 1 schedule.
- Done: Rest. No Strava activity 23 Sep `[data, Strava]`.
- Next morning (24 Sep): woke with both ankles tender; took a few steps of walking before the
  tenderness went. Fine once moving `[stated, 2026-09-24]`. No score given yet, so the field
  stays `pending`.
- Review: That is first-steps stiffness — the signal that matters — and it's up on 23 Sep
  (1/10, sensitive, not stiff) after a rest day, not a training day. One rising morning, not
  two, so nothing triggers yet: Session B tonight stands, calf work stays in. If Friday
  morning is worse again, that's two rising mornings — hold Saturday's long run at 8km and
  drop the next quality session. Both ankles rather than one side is worth watching.

## [2026-09-24] review | Achilles next-AM after rest day (23 Sep) — correction
`achilles_next_am` on the 2026-09-23 rest entry resolved from `pending` to 1 `[stated,
2026-09-24]`. The tenderness was in the soft tissue around the Achilles, not the tendon
itself, and he'd been drinking the night before, which he says usually makes mornings worse
even after a rest day `[stated, 2026-09-24]`. That corrects the rest entry's review, which
read the morning as rising: the score is 1/10, the same as 23 Sep. Flat, not climbing, no
trigger. Session B tonight stands.

## [2026-09-24] model | Alcohol noted as a morning-symptom confounder
Added to `observations.md` → Confirmed: drinking the night before usually makes the next
morning's ankle/Achilles-area symptoms worse, even on a rest day `[stated, 2026-09-24]`. Tied
to the Achilles rule that two rising mornings trigger action, so a morning after drinking gets
noted as confounded rather than counted blind.

## [2026-09-24] block | Week 1 swap: run Thursday, gym Saturday
Jack's call `[stated, 2026-09-24]`: run tonight, move Session B to Saturday. The Week 1 table in
`blocks/2026-09-foundations.md` stays as planned; this is the change against it.

| Day | Was | Now |
|---|---|---|
| Thu 24 | Gym — Session B | Easy 5km, slow (5:45–6:15/km, RPE ≤4, no strides) |
| Fri 25 | Rest | Rest |
| Sat 26 | Long — 8km | Gym — Session B |
| Sun 27 | Easy — 5km | Long — 8km |

Running volume unchanged: the Sunday easy 5km moves to Thursday, the long run moves to Sunday.
The swap removes the Sat/Sun back-to-back running days. Cost: Session B's deadlift and heavy
calf work sit the day before the long run. At 8km easy that's acceptable. If legs are flat on
Sunday, shorten it rather than push.

## [2026-09-24] run | Easy — Foundations wk1 (swapped from Sun)
```yaml
planned: yes
achilles_next_am: 1
beyond_plan: none
duration_min: 34
distance_km: 5.01
avg_pace: 6:28
run_type: easy
relative_effort: 7
```
- Planned: Easy 5km, slow (5:45–6:15/km, RPE ≤4, no strides). This is Sunday's easy run moved to
  Thursday, with Session B moving to Saturday (see the 2026-09-24 `block` entry).
- Done: 5.01km, 32:25 moving (33:54 elapsed), avg pace 6:28/km, avg HR 126 (max 144), 17m
  elevation, Victoria Park, run with Ruth `[data, Strava activity 20314126911]`
- Beyond plan: none
- Review: Easy was actually easy. Pace sat below the 5:45–6:15 band and HR averaged 126, which
  is 14 bpm under Monday's easy run (140 @ 5:50). Fastest 1k was 5:15, a brief surge and not a
  pattern. Running with someone else kept it conversational. Worth repeating. Friday morning
  is the next Achilles check.

## [2026-09-24] model | 80% easy target counted by distance, not time
Jack's call `[stated, 2026-09-24]`. §5 of `training-model.md` said "~80% easy / 20% harder, by
time", but the source for the figure (Muniz-Pumares 2024 **[W]**, via
`raw/research/01-achilles-and-endurance-structure.md`) measures share of mileage. The model now
says "by distance" and notes that by time the easy share is higher. The reference page now says
"of their mileage" too. The finding that the target has never been met still stands: the
grey-zone analysis measured time, and easy km take longer to run, so easy's share by distance
is lower still than the ≤⅓ recorded by time.

## [2026-09-24] ingest | Elite vs recreational intensity distribution filed
Filed from a question Jack asked, at his request `[stated, 2026-09-24]`. Added to
`references/evidence-endurance-structure.md` → Intensity distribution: elites follow the same
pyramid as the fastest recreational marathoners **[W]**, at far higher volume; Bakken's easy
runs sit under 70% HRmax **[H]**, tighter than the 75–80% guide. Also noted on the Muniz-Pumares
line that group cut-offs aren't recorded and the paper hasn't been checked directly. No new raw
source. Everything is compiled from what `raw/research/` already held.

## [2026-09-25] block | Sessions move days freely, adherence judged per week
Jack: sessions will change days regularly and that doesn't matter. What matters is finishing a
week having missed a session, or having done something other than what was planned `[stated,
2026-09-24]`. So a day move is no longer a plan change: nothing is edited, logged or committed
for it. The dashboard now matches each logged session to a planned one anywhere in that week.
It tries the same session on the same day first, then the same session on any day, then any
session of the same kind, which it flags as not as planned. A session only counts as missed
once the week has ended without it. Mid-week, the dashboard lists what's still to do. It
flags as not as planned any session done in place of a different one, logged `planned:
partial`/`no`, beyond plan, or extra. Block adherence is now counted by session, not by day.
`plan-training` and the Foundations block's schedule intro updated to match.
The 2026-09-24 swap entry above stays as history; under this rule it didn't need logging.

## [2026-09-25] rest | Rest day — Foundations wk1
```yaml
planned: yes
achilles_next_am: 1
beyond_plan: none
```
- Planned: Rest (Friday evening busy).
- Done: Rest.
- Morning (25 Sep): both ankles sensitive, "very aware", not painful, 1/10 `[stated,
  2026-09-25]`. Added to the 24 Sep run entry as `achilles_next_am`, with Jack's agreement,
  because that entry was logged before the morning.
- Review: Third 1/10 morning in a row. Flat, inside the Achilles rules. Jack says it feels
  more sensitive this week since starting the calf work than last week without it `[stated,
  2026-09-25]`. The log has no calf work so far this week: Session A (22 Sep) had none, and
  Session B moved to Saturday. Asked what he meant. There are no morning scores for last week,
  so a week-on-week comparison isn't possible yet. Manage carefully: Saturday's calf work
  starts conservative, and neither calf load nor running goes up until the mornings stay ≤1.

## [2026-09-25] review | Correction: Session A did include calf/ankle work
Correcting the 2026-09-25 rest entry, which said the log had no calf work this week. Session A
(22 Sep) had calf/ankle work in the warm-up `[stated, 2026-09-25]`. The 22 Sep gym entry didn't
record it, because the Done line only lists the main exercises. Exact drills not yet given.
Jack's read is that this week's extra sensitivity comes from the increased load. That's
plausible: this is the first full gym week after 0.2–0.9 sessions/wk, with heavy squats, split
squats and the calf/ankle warm-up all new, while running went down (~19km, 3 runs → ~12km,
2 runs `[data, Strava, 14–25 Sep]`). But it can't be pinned on one cause yet `[inferred]`.
Scores 1, 1, 1: flat, inside the rules.

## [2026-09-25] review | Session A (22 Sep) warm-up, as planned
Warm-up content for the 22 Sep gym entry, from the session plan `[stated, 2026-09-25]`:
- Mobility, 10 min, 1 round: child's pose side-to-side, cat-cow, fire hydrants, scorpions,
  90/90s, sunrise-arc lunge.
- Foot and ankle, bodyweight: tibialis raises 1×15; short-foot holds, single-leg balance,
  heel walks and toe walks, 3×20s each. No pogos: the reactive gate isn't cleared.

This is low tendon load. No hopping, and only light calf work (toe walks). So it's an unlikely
main cause of this week's sensitivity. The heavier new load was loaded ankle dorsiflexion
under the bar and dumbbells: back squat 3×5 @80kg, Bulgarian split squat 3×8/leg, weighted
march `[inferred]`.

## [2026-09-25] model | Warm-up recorded in every session log
Agreed with Jack `[stated, 2026-09-25]`: the Done line of a session entry now starts with the
warm-up. It names the drills and gives sets × reps for anything that loads the ankle or calf.
This week's Achilles question needed the 22 Sep warm-up, and it had only survived in the
claude.ai session plan. `review-training` updated and its zip rebuilt.

## [2026-09-26] run | Long — Foundations wk1
```yaml
planned: yes
achilles_next_am: 1
beyond_plan: none
duration_min: 45
distance_km: 8.09
avg_pace: 5:33
run_type: long
relative_effort: 47
```
- Planned: Long 8km @ 5:30–6:00/km or slower (week 1). Back on its original day. Session B,
  swapped onto Saturday on 24 Sep, isn't done yet.
- Done: 8.09km, 44:49 moving, avg pace 5:33/km, avg HR 146 (max 159), 21m elevation,
  Victoria Park loops. Mile splits even, ~5:25–5:40/km `[data, Strava activity 20336464660]`
- Beyond plan: none
- Review: Distance on the ceiling and pace inside the band, but at its fast end, and the long
  run's band says "or slower". HR 146 is about 77% of the age-estimated max (~190): at the top
  of the 75–80% easy guide, and 6 bpm above Monday (140 @ 5:50) for 17 s/km faster. Easy, not
  grey zone, but not much margin. Next long run, aim for ~5:50 and let HR sit in the low
  140s. Session B still to do this week.

## [2026-09-26] block | Week 2 schedule, Foundations
Agreed with Jack `[stated, 2026-09-26]`. Constraint: Swansea Tuesday–Wednesday, with a possible
Wednesday morning run. Three runs (easy 5km + strides, easy 6km, long 10km) and two gym
sessions (A Thursday, B Sunday). This assumes Session B from week 1 happens Sunday 27 Sep.
Only one thing rises this week: running, as planned. Calf load holds at the starting dose
because of the week's mild ankle sensitivity: 1/10 on four straight mornings, 23–26 Sep. The
long run drops back to 8km if any morning goes above 1. Also noted: Jack used a massage gun on
his calves before the 26 Sep run and found it helped `[stated, 2026-09-26]`.

## [2026-09-26] ingest | Max HR estimated from Strava race efforts
Filed at Jack's request `[stated, 2026-09-26]`, to be updated as data improves. New
`## Heart rate` section in `athlete.md`. Max HR is at least 190 (Hackney Half, 19 May 2024),
with 190 as the working value. The true max is probably 190–195 `[inferred]`. The 5k PB's HR
data is unreliable. Until now the model's only max HR was Strava's age-formula figure. From
Strava, no new raw source.

## [2026-09-27] ingest | Strava Relative Effort history
Pulled Relative Effort for every Strava activity that has one into
`raw/history/strava-effort-2021-2026.csv` `[data, Strava, 22 Aug 2021 → 26 Sep 2026]`: 959
activities. Nothing before 22 Aug 2021 has it (no heart rate), and neither do the three Macyard
backyards (entered without heart rate). One artefact kept as Strava has it: 28 Jul 2026 gym
session scores 79 because the watch ran for 13 hours.

## [2026-09-27] model | relative_effort added to run and gym entries
Agreed with Jack `[stated, 2026-09-27]`: `run` and `gym` metrics blocks gain `relative_effort`,
Strava's number copied as-is, omitted when an activity has none. It lets the dashboard draw a
Fitness line (Strava's method: daily Relative Effort, 42-day exponential average) with fatigue
(7-day) and form (fitness minus fatigue) alongside. `CLAUDE.md` log format and `review-training`
updated; skill zip rebuilt.

## [2026-09-27] gym | Session B — Foundations wk1 (full gym)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 92
gym: full
session: B
reactive_level: 1
relative_effort: 11
```
- Planned: Warm-up (mobility, tibialis raises 1×15, short-foot/balance/heel+toe walks 3×20s each, no pogos). Reactive L1 isometric seated calf holds 5×30s. Deadlift ramp (bar×10 → 60×5 → 80×3) then working sets 3×5 @~90kg RPE7, straps on (85kg if heavy after Saturday's long run). Superset: heavy slow calf raise bent + straight knee 3×8 each at bodyweight only (calf dose held for the week's ankle sensitivity) + bench or DB press 3×8 ~50kg RPE7. Superset: Copenhagen plank short lever 3×15–20s/side + barbell row 3×8 ~45kg. Cool-down stretches.
- Done: Warm-up: mobility round; tibialis raises 1×15; short-foot holds, single-leg balance, heel walks, toe walks 3×20s each; no pogos. Cycled 2.5km to the gym beforehand. Isometric seated calf hold: 1 calibration hold with 25kg dumbbell (easy, "felt like nothing"), then 5×30s @25kg on the seated calf raise machine, 30s rest (shortened from 60s). Deadlift ramp as planned, working 3×5 @90kg RPE7, no straps (none available) — reps done slightly faster and more explosive, grip held on all sets. Heavy slow calf raise straight-knee and bent-knee 3×8 each @bodyweight. Flat DB press (bench busy) 2×8 @20kg, 1×8 @22.5kg RPE7. Copenhagen plank short lever on bench, 3 holds/side as planned. Barbell row 3×8 @45kg. Cycled 2.5km home; cool-down stretches done at home. `[stated]`
  Strava: 91:55, relative effort 11, no exercise sets recorded; the cycling isn't a separate activity `[data, Strava activity 20350520160]`
- Beyond plan: none. Bench → DB press is a listed option in the block, and no straps is an equipment gap, not a change.
- Capacity: not reported.
- Review: Everything done as planned, calf load held at the starting dose as the week required. Deadlift 3×5 @90kg without straps, grip held: moving faster cut the time the bar hangs in the hands. That's one data point on the grip-limiter finding, and it doesn't yet say whether grip limits a genuinely heavy set. Isometric load now calibrated: 25kg on the machine was "good work", while 25kg on dumbbells on the knees was nothing, so start from the machine number next time and don't compare the two. Level 1 counts as clean only if pain during the holds stays ≤3/10. None was reported, so ask next session before progressing.
- Questions raised (Jack wants these to build the model):
  - Box-drop landings without rebound — do they fit? Answered: they're depth drops, Level 5 of the reactive progression. The landing, not the jump, is the high Achilles load, so removing the rebound doesn't make them lighter on the tendon. Landing drills are valid for knee/ACL prevention but aim at the tendon the reactive ladder protects. No change to the model.
  - Copenhagen plank on a bench or a Swiss ball? Answered: bench. On a ball the effort splits into balance and the adductor load can't be controlled or compared. Jack has done Copenhagen planks on a ball before `[stated, 2026-09-27]`, so the block's "never trained" is wrong: the bench version is new, the exercise isn't.
  - Running to/from the gym (2.5km each way) as "free mileage" `[stated, 2026-09-27]`. Answered: it isn't free for the Achilles — ~10km/week across two gym days would add about half to current running. Proposed to count commute runs as planned easy mileage replacing an easy run, not added on top. Needs a model/planning decision from Jack.
  - Also explained in session: RPE (as reps in reserve), and why rest between isometric holds can drop to 30s at this load.
- Also noted: weighed 77.7kg at the gym, clothed and after breakfast `[stated, 2026-09-27]` — not a clean reading; not usable for the seated calf raise ≥1×BW gate until taken under standard conditions.

## [2026-09-27] review | Achilles after the 26 Sep long run; Copenhagen history corrected
- `achilles_next_am` on the 26 Sep run filled as 1. Jack: better this morning, worse last night
  `[stated, 2026-09-27]`. The evening after the long run plus Session B was the sensitive
  point, and it settled by morning. That's within the rules: settled by next morning, and five
  straight mornings at 1 (23–27 Sep). No evening score was given.
- Corrected at Jack's confirmation: Copenhagen planks were not "never trained". He has done
  them sparsely on a Swiss ball, and the bench version is new `[stated, 2026-09-27]`. Fixed in
  the Foundations block and `training-model.md` §6. The old claim is now under Refuted in
  `observations.md`.

## [2026-09-27] model | Getting to the gym is free choice; commute runs logged, not matched
Jack wants to cycle, run or use the flat gym without it affecting the week's plan `[stated,
2026-09-27]`. He didn't want commute runs to replace a planned run. Agreed handling: a run
leg to or from the gym logs as its own `run` entry titled `Commute — …`. The dashboard leaves
it out of session matching, so it's never "extra" and never stands in for a planned session.
Its km count toward the week. Claude's view, on record for Jack to weigh: at ~20 km/wk,
running both legs on two gym days adds up to ~10 km, about +50%. Treat it as real load: cycle
in any week a morning reaches 2+. `review-training` updated and its zip rebuilt; dashboard
matching updated.

## [2026-09-27] ingest | Research pass 3: ramp (warm-up) sets before lifting
Run at Jack's request `[stated, 2026-09-27]`. New raw source `raw/research/03-warm-up-sets.md`,
summarised in `references/evidence-gym-pool.md` under Warm-up and cool-down. This was web
search only: publisher and PubMed hosts are blocked from this environment, so it rests on
abstracts and search summaries, and the grades are provisional.

Takeaways:
- Warming up helps performance generally **[W]**.
- Ramp sets raise 1RM and bar speed **[I]**.
- Best-supported structure: load up, reps down, finishing near the working load **[I]**, with
  mixed results.
- No direct evidence that ramp sets prevent lifting injuries **[H]**.

Jack's 22 Sep squat ramp (bar×10, 50×8, 65×5, 75×3 → 3×5 @80kg) is front-loaded with reps:
the 50×8 set does more work than the evidence needs `[inferred]`. Proposed to Jack: change
`training-model.md` §8 to "ramp: load up, reps down, last set ~85–90% of working load for
1–2 reps". Not applied; it needs his agreement.

## [2026-09-27] model | Ramp sets: load up, reps down
Agreed with Jack `[stated, 2026-09-27]`, following research pass 3. `training-model.md` §8
now sets the default ramp for anchor lifts: bar × 8–10 → ~50% × 5 → ~70% × 3 → ~85–90% × 1–2
of the working load. Evidence **[I]** for the shape and **[H]** for the exact percentages. It
replaces rep-heavy ramps like 22 Sep's 50×8. Session plans use it from the next session.

## [2026-09-28] run | Easy + strides — Foundations wk2
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 39
distance_km: 6.72
avg_pace: 5:44
run_type: strides
relative_effort: 21
```
- Planned: Easy 5km @ 5:30–6:00/km + strides 4–6×20s, relaxed-fast, full recovery.
- Done: Easy 5km, then 4×20s strides with 1 min recoveries, then a slow cool-down jog home
  `[stated]`. As one activity: 6.72km, 38:32 moving, avg pace 5:44/km, avg HR 139 (max 169
  during the strides), top speed 6.46 m/s (~2:35/km) `[data, Strava activity 20367675209]`
- Beyond plan: none. The extra ~1.7km is the cool-down jog, and the model asks for one
  (rule 8).
- Review: Easy part genuinely easy: avg HR 139 is ~73% of 190, and the loops ran at 134–138.
  Four strides, the bottom of the 4–6 range, a sensible first time back. HR peaked at 169,
  normal for strides, and dropped back between them. First strides of the block, so
  tomorrow's morning score counts: stride loading is new for the Achilles.

## [2026-09-29] rest | Rest day (travel to Swansea) — Foundations wk2
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
```
- Planned: Rest (travel to Swansea).
- Done: Rest.
- Mornings: 0/10 Achilles on both 29 and 30 Sep, the two mornings after the first strides of
  the block. Calves stiff both mornings, no pain `[stated, 2026-09-30]`.
- Review: The Achilles took the strides well: 0, 0, after five mornings at 1. The calf
  stiffness is muscle, not tendon, most likely from new strides on top of Sunday's calf work
  plus travel `[inferred]`. Jack skipped the optional Wednesday 6km: tired, calves stiff. The
  plan already moves it to Friday. Friday runs only if the calves feel normal, and the 10km
  long run takes priority over it.

## [2026-09-30] rest | Rest day (optional run skipped) — Foundations wk2
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
```
- Planned: Easy 6km, optional, morning in Swansea; the plan moves it later in the week if skipped.
- Done: Rest. Run skipped: tired, calves stiff `[stated, 2026-09-30]`.
- Morning (1 Oct): 0/10, feels good again, calf stiffness gone. Tired from a busy work week
  `[stated, 2026-10-01]`.
- Review: Third straight 0. Calves recovered in 48 hours. Rest of the week: easy 6km tonight,
  Session A Friday, long run Saturday, Session B Sunday. Work tiredness is real load too, so
  keep tonight genuinely easy.

## [2026-10-01] run | Easy — Foundations wk2
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 38
distance_km: 6.56
avg_pace: 5:45
run_type: easy
relative_effort: 26
```
- Planned: Easy 6km @ 5:30–6:00/km. Wednesday's optional run, done Thursday. Asked to keep it at
  the slow end (5:50–6:00), no strides, given a tiring work week.
- Done: 6.56km, 37:44 moving, avg pace 5:45/km, avg HR 141 (max 164), 20m elevation, Victoria
  Park `[data, Strava activity 20410120226]`
- Beyond plan: none
- Review: Easy, slightly quicker than the 5:50–6:00 asked for but inside the band. Most loops
  sat at HR 127–139. One stretch reads a flat 160–163 at unchanged pace and power (~195W): the
  same flat-line pattern as the 29 Jan 2025 5k, so likely a sensor artefact, and it pulls the
  141 average up `[inferred]`. Week so far: 2 of 5 planned sessions (both easy runs done).
  Session A Friday, long run Saturday, Session B Sunday.

## [2026-10-02] gym | Session A — Foundations wk2 (flat gym, stopped early)
```yaml
planned: partial
achilles_next_am: 1
beyond_plan: none
duration_min: 64
gym: flat
session: A
relative_effort: 9
```
- Planned: Warm-up (mobility round; tibialis raises 1×15; short-foot holds, single-leg balance, heel/toe walks 3×20s each). Front squat ramp bar×10 → 30×5 → 45×3 → 55×1–2, then working 3×5 @~60kg RPE7, ceiling 65kg. Superset: Bulgarian split squat 3×8/leg @14kg + Pallof press 3×10/side @9.1kg. Superset: weighted march 3×30s/leg @16kg (no bands at flat gym) + half-kneeling single-arm cable pulldown 3×8/side (no lat pulldown at flat gym). Seated DB shoulder press 3×10 @14kg. Cool-down.
- Done: Warm-up as planned. Front squat ramp as planned, working 3×5 @60kg. Bulgarian split squat 3×8/leg, supersetted with cable woodchop 3×10/side @11.3kg on the rope (swapped in for Pallof press). Weighted march 3×30s/leg @16kg, supersetted with DB bench 3×10 @16kg (misread the plan — done in place of the cable pulldown). Pulldown, shoulder press and cool-down not done: stopped early — "tired because of the week and can't be bothered" `[stated]`.
  Strava: 63:36, relative effort 9, no exercise sets `[data, Strava activity 20423580958]`
- Beyond plan: none. Woodchop for Pallof and DB bench for pulldown are swaps, not added volume. Net effect: no upper pull this session, one push exercise instead of two.
- Capacity: not reported.
- Review: The front squat is the first data point for the block's squat-variant comparison. 60kg at RPE7, against 80kg back squat last week, so the expected ~80% ratio held. The flat gym was chosen for the lighter loads front squat needs `[stated]`. The woodchop swap changes what's trained: Pallof press trains resisting rotation, which is the trunk's main job while running; woodchops train producing it. Fine once, but Pallof stays the default. The missed pull continues a pattern — upper body was already flagged as too thin, and today lost its only pull. Stopping early from a tiring week is adherence data for the block review, not a failure. The session ran the day before the 10km long run (Jack's preferred order: gym Fri → long Sat → gym Sun).
- Questions raised (to build the model):
  - Lat pulldown at the flat gym with only a tricep-style cable? Answered: half-kneeling single-arm cable pulldown on a D-handle or rope is the best substitute; a kneeling pulldown if a straight bar turns up; single-arm DB row as the fallback. Worth adding to the flat-gym swaps.
  - Woodchop vs Pallof press: answered as above. They aren't interchangeable, because anti-rotation is the point of the slot.

## [2026-10-03] run | Long — Foundations wk2
```yaml
planned: yes
achilles_next_am: 1
beyond_plan: none
duration_min: 57
distance_km: 10.01
avg_pace: 5:39
run_type: long
relative_effort: 56
```
- Planned: Long 10km @ ~5:50/km, HR low 140s; 8km if any morning was above 1.
- Done: 10.01km, 56:34 moving (63:08 elapsed), avg pace 5:39/km, avg HR 145 (max 155), 79m
  elevation, Regent's Canal. "Ran as slow as I could… trundling along enjoying myself"
  `[stated]` `[data, Strava activity 20431447548]`
- Beyond plan: none
- Review: First 10km of the block, on the ceiling. A little quicker and higher than asked
  (5:39 vs ~5:50, HR 145 vs low 140s), but inside the easy band and the 75–80% HR guide (~76%
  of 190), and it felt easy. HR was very steady, 142–150 throughout with no upward drift
  across the hour, which is a good aerobic sign. His natural easy now looks like ~5:40/km
  at 140–145 `[inferred]`: not a breach, so the "go slower" note can rest unless HR starts
  drifting. Week 2: four of five planned sessions done, Session B Sunday.

## [2026-10-04] gym | Session B — Foundations wk2 (full gym)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 101
gym: full
session: B
reactive_level: 1
relative_effort: 12
```
- Planned: Warm-up (mobility round; tibialis raises 1×15; short-foot holds, single-leg balance, heel/toe walks 3×20s each; no pogos). Reactive L1 isometric seated calf hold 5×30s @25kg machine, 30s rest, Achilles ≤3/10 during. Trap-bar deadlift ramp bar×10 → 50×5 → 70×3 → 80×1–2, then working 3×5 @~90kg RPE7, ceiling 95kg. Superset: heavy slow calf raise straight + bent knee 3×8 each @bodyweight + DB press 3×8 @20kg RPE7. Superset: Nordic curl eccentric-only 2×3 + barbell row 3×8 @45kg. Cool-down, extra hamstrings.
- Done: Cycled 2.5km to the gym. Weighed 77.6kg with shoes on `[stated]`. Warm-up as planned. Isometric seated calf hold on the machine: 3×30s @20kg (meant to be 25kg, misread; easy), then 3×30s @35kg ("better and challenging, still managed"), 30s rest. Achilles 0/10 during the holds and on the day `[stated]`. Trap-bar ramp as planned, top ramp set 80×2, working 3×5 @90kg RPE7. Heavy slow calf raise straight + bent knee 3×8 each @bodyweight, supersetted with seated DB shoulder press 3×10 @15kg (swapped in for DB press). Nordic curl eccentric-only 2×3 as written, supersetted with single-arm DB row 3×8/side @30kg ("ok but hard"; swapped in for barbell row). Cool-down.
  Strava: 100:59, relative effort 12, no exercise sets `[data, Strava activity 20451903375]`
- Beyond plan: none. Six isometric holds instead of five, with the first three a mis-loaded warm-up, not added dose. Both swaps are like-for-like slots.
- Capacity: not reported.
- Review: Second clean Level 1 session: 0/10 during holds, and the working load moved 25 → 35kg because 25kg had already become easy in a week. Two clean L1 sessions meet the progression rule, so Level 2 opens next session if tomorrow morning stays ≤1. The trap bar's first data point is 90kg 3×5 at RPE7, matching last week's conventional deadlift exactly, so the variant comparison has a like-for-like pair; grip wasn't raised as an issue on the neutral handles. Shoulder press was swapped in for DB press on purpose: Friday's misread DB bench and skipped shoulder press had left the week with two horizontal presses and no overhead press. 15kg seated 3×10 versus 14kg standing near failure on 22 Sep is a fair, not like-for-like, comparison. The single-arm row at 30kg is well above the 18kg done at the flat gym and closes Friday's missing pull. Nordics were a first exposure at minimal dose; watch for hamstring DOMS over the next 48h before week 3's session. Weight 77.6kg in shoes after cycling, consistent with last week's 77.7kg on the same scale; still not a standard-conditions reading. Strava's 101 min is well over the ~60 planned. Not confirmed whether it includes the ride home.
- Questions raised (to build the model):
  - Should Session B swap out DB press when Session A already had DB pressing? Answered: repeating a push across the week is normal, and is how the plan doses it twice. The real issue was the direction balance after Friday's swap — the vertical push was missing — so shoulder press filled it. Rule worth keeping: when a session swap leaves a movement direction uncovered that week, fill it in the next session rather than repeating the covered one.

## [2026-10-04] model | "One variable at a time" rule removed
Jack asked whether the rule was evidence-based, and said he doesn't want it if not `[stated,
2026-10-04]`. It isn't. Principle 5 ("volume or intensity, never both in the same
fortnight") traces to the research report's synthesis, which rests on a premise since
corrected: the July 2026 flare came with no intensity rise (`observations.md` → Hypotheses).
The references grade the 10% rule and ACWR as unsupported. What they support **[W]** is
avoiding single-session spikes, building chronic load, and previous injury as the main risk
factor. Removed from `training-model.md` §4 (slot kept, with the reason) and from the checks
in `programme-session` and `plan-training` (programme-session zip rebuilt).

Also withdrawn: Claude's own "only one thing rises each week, gym or running", added 26 Sep
from Jack's "manage carefully" (25 Sep). It was Claude's extension, not his rule, and was
never tagged `[inferred]`. Jack cycled both ways to the 4 Oct Session B `[stated, 2026-10-04]`.

`CLAUDE.md` rule 5 still carries the old wording. Claude can't edit `CLAUDE.md` in this
session; Jack to remove it.

## [2026-10-04] block | Week 3 schedule, Foundations
Agreed with Jack `[stated, 2026-10-04]`. Constraint: busy Wednesday evening. Four runs (easy
5km + strides, easy 5km, easy 6km + strides, long 10km; ~26km, up from ~21km) and two gym
sessions (A Tuesday, B Sunday). Reactive Level 2 opens Sunday if the 5 Oct morning is ≤1.
Two changes from the block's original week 3, both Jack's call after the one-variable rule
was removed: the long run holds at 10km instead of dropping to 8km (10km is the recent
longest, so no spike **[W]**), and calf progression is no longer held back for running.

## [2026-10-04] model | Weekly plans carry their reasoning and a recency check
Jack wants to understand the logic and evidence behind each week, not only each gym session.
He wants it critical, so he learns as he goes and blocks aren't shaped by recency bias
`[stated, 2026-10-04]`. `plan-training` now requires, under each week's table:
- a `Why this week` table (decision → reason → graded source);
- a `Weak points` list.

It also requires a recency check before a week is shown: every change from the block's
planned week must name its source, and recent conversation is tagged as such. Removed a
leftover "progress one variable only" line from the same skill. Week 3 in the Foundations
block now has both sections.

The first critical find: week 3 puts Session B (pogos + heavy calf) the day after the long run
and Monday's strides the day after Session B, against the 48–72h spacing guidance
**[W/H]**. Put to Jack for a decision.

## [2026-10-04] block | Week 3 revised for tendon spacing; heel-raise baseline added
Agreed with Jack `[stated, 2026-10-04]`. Changes:
- Level 2 pogos move from Sunday's Session B to Tuesday's Session A warm-up: 72h after the long
  run, 48h after Sunday's calf work.
- Monday's strides are dropped, keeping Monday clear of Session B.
- Strides run once this week, on Thursday.
- Wednesday morning: a single-leg heel-raise baseline at home, fresh, with the protocol now
  written into `tests.md`. The run moves later that day, or to Friday.

Reason: 48–72h spacing for reactive and heavy calf work **[W/H]**, and giving the block a
capacity measure so progressions don't rest on symptom scores alone. Left in place: Session
B's heavy calf the day after the long run (weaker end of the guidance, tolerated in week 2).

## [2026-10-05] run | Easy — Foundations wk3
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 33
distance_km: 6.01
avg_pace: 5:34
run_type: easy
relative_effort: 15
```
- Planned: Easy 5km @ 5:30–6:00/km, no strides (dropped to keep Monday clear of Session B).
- Done: 6.01km, 33:28 moving, avg pace 5:34/km, avg HR 137 (max 157), Victoria Park and
  canal `[data, Strava activity 20463899587]`
- Beyond plan: none. 6km against 5km planned is inside the block's ±1km.
- Review: Easy and very even: HR held at 136–139 on every segment. Compared with week 1's
  first easy run (21 Sep: 5:50/km at HR 140), this is 16 s/km faster at a slightly lower HR.
  It's the first sign of aerobic gain, but there's one pair of runs, and the conditions differ
  `[inferred]`. Pace sits at the fast edge of the band, fine while HR stays this flat.

## [2026-10-06] gym | Session A — Foundations wk3 (full gym, busy)
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
duration_min: 77
gym: full
session: A
reactive_level: 1
relative_effort: 13
```
- Planned: Warm-up (mobility round; tibialis raises 1×15; short-foot holds, single-leg balance, heel/toe walks 3×20s each) + Level 2 pogos 2×10, gated on the 5 Oct morning ≤1. Back squat ramp bar×10 → 50×5 → 65×3 → 80×1–2, then working 3×5 @~85kg RPE7, ceiling 90kg. Superset: Bulgarian split squat 3×8/leg @16kg + Pallof press 3×10/side @9.1–11kg. Superset: banded march 3×30s/leg + lat pulldown 3×8 @~38kg. Seated DB shoulder press 3×10 @15kg. Cool-down. No extra calf work (heel-raise baseline Wednesday morning).
- Done: Warm-up as planned; pogos skipped — "didn't feel mentally ready" `[stated]`. Back squat ramp as planned, working 3×5 @90kg. Bulgarian split squat 3×8/leg @17.5kg, supersetted with seated DB shoulder press 3×10 @15kg — "easy, so much easier than last time" `[stated]` (moved up from the end because the gym was busy). Banded march 3×30s/leg, medium (yellow) band — "good/hard" `[stated]`. Lat pulldown 1×8 @38kg, then single-arm DB row 2×8/side @30kg (machine taken). Pallof press not done — gym too busy. Cool-down done.
  Strava: 77:05, relative effort 13, no exercise sets `[data, Strava activity 20479773450]`
- Beyond plan: none. Squat at 90kg is over the ~85kg target but inside the stated ceiling; split squat 17.5kg vs 16kg planned is a small step on a lift done twice before at 14kg.
- Capacity: not reported.
- Review: Back squat 3×5 @90kg, up from 80kg two weeks ago. That's the top of the allowed range, so next odd week holds at 90kg rather than adding more, unless it was clearly easier than RPE7 (not reported). Shoulder press 15kg went from a solid working weight on 4 Oct to "easy" two days later; mostly re-learning the movement, but a clear cue to move to 16–17.5kg next time. Pull covered in full across two pieces of kit, which matters after two Session As that lost it. Level 2 pogos weren't started: the gate hasn't been closed or reset, it's simply not yet used — they go in the next session that has them, provided mornings stay ≤1. The 5 Oct morning score that gated them is still pending in the log. Busy-gym reshuffling cost the Pallof press; see the trunk-slot change below.
- Questions raised (to build the model):
  - Pallof press replacement — "it sucks" `[stated]`, and it needs a free cable. Answered: whatever replaces it should do the same job, resisting the trunk being pulled out of line (twisting, tipping, arching), not creating movement, which rules out chops and crunches. Options: suitcase carry (resists tipping sideways; builds grip; one dumbbell, works at both gyms), dead bug (resists arching; floor only), side plank (resists side-bending). Jack's call: rotate between them rather than fix one — "let's mix it up" `[stated]`.

## [2026-10-06] block | Session A trunk slot rotates between anti-movement exercises
Jack's call `[stated, 2026-10-06]`: Pallof press is tedious and needs a free cable, so Session
A's trunk slot rotates instead. One per session from suitcase carry (the default when busy or
at the flat gym), dead bug, side plank, or Pallof press when a cable is free. Every option
resists the trunk being moved, which is the slot's purpose. Rotational and flexion exercises
(woodchop, crunch) don't qualify. Foundations block Session A #3 updated. All four are already
in `training-model.md` §6's trunk pool except the suitcase carry, a loaded carry, used here
for its anti-lateral-flexion job `[inferred]`.

## [2026-10-07] rest | Rest day (busy evening) — Foundations wk3
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
```
- Planned: Heel-raise baseline in the morning, easy 5km later (or Friday).
- Done: Rest. Baseline forgotten `[stated, 2026-10-08]`; the run moves to later in the week.
- Review: Achilles 0/10 every morning this week (5–8 Oct) `[stated, 2026-10-08]`. Baseline
  rescheduled to the next fresh morning, ≥72h after heavy calf work and before any run that
  day.

## [2026-10-08] run | Easy — Foundations wk3
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 43
distance_km: 7.53
avg_pace: 5:41
run_type: strides
relative_effort: 35
```
- Planned: Easy 6km @ 5:30–6:00/km + strides 4–6×20s.
- Done: 7.53km, 42:50 moving, avg pace 5:41/km, avg HR 141 (max 174), Victoria Park
  `[data, Strava activity 20506425572]`. Strides not reported. The data shows one faster
  250m (~4:26/km, HR 168), not a clear set of strides. Several segments read a flat 122,
  the same sensor dropout as before.
- Beyond plan: 1.5km over the 6km plan, outside the block's ±1km. Why not reported.
- Review: The pace and HR were easy, but this is the second run this week over its planned
  distance (Mon 6.0 vs 5, Thu 7.5 vs 6). That's small on its own, and it's exactly the
  creep the model watches for: extras are meant to be pre-agreed and small, never more
  distance on the day `[stated]` model §3. Week so far: Mon 6.0 + Thu 7.5 = 13.5km of 26km
  planned, with the Wednesday 5km and Saturday's 10km to come. Doing both would take the week
  to ~28.5km.

## [2026-10-08] review | Correction: 8 Oct run was not over plan
Corrects the 2026-10-08 run entry. Jack ran the planned 6km, then 6×20s strides with 20s jog
recoveries, then a cool-down jog `[stated, 2026-10-08]`. The extra ~1.5km was strides,
recoveries and cool-down, which the model asks for (rule 8), as on 28 Sep. So `beyond_plan`
should read `none` and `run_type` `strides`. The entry's "second run over plan" review is
withdrawn: Monday's 6km was inside the ±1km allowance, and tonight wasn't over at all. Claude
read the total distance without asking what it contained. Ask before calling distance creep.

One real note: 20s jog recoveries are short for strides. The model asks for full recovery
(§5), so each stays relaxed-fast and they don't turn into intervals.

## [2026-10-08] model | End-of-week summary added
Jack asked for a summary at the end of every week: progress, what went well or badly, what to
watch, and a hint for next week `[stated, 2026-10-08]`. `review-training` gains Mode 1b. It
runs once the week's last session is logged or when the next week is being planned, written
from the metrics blocks and Strava, and saved under the week in the block file plus a
`review` log entry. `plan-training` now starts from the last week's summary.
`review-training.zip` rebuilt. First one due after week 3's Session B (11 Oct).

## [2026-10-09] rest | Rest day — Foundations wk3
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
```
- Planned: Rest, or Wednesday's 5km (optional, not done).
- Done: Rest. Achilles 0/10 on 9 and 10 Oct mornings `[stated, 2026-10-10]`.

## [2026-10-10] run | Long — Foundations wk3
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 74
distance_km: 11.87
avg_pace: 6:12
run_type: long
relative_effort: 30
```
- Planned: Long 10km at natural easy pace (~5:40/km), HR flat.
- Done: 11.87km, 73:40 moving (80:52 elapsed), avg pace 6:12/km, avg HR 136 (max 151), 88m
  elevation, Victoria Park, Hackney Marshes and the Olympic Park
  `[data, Strava activity 20527306204]`
- Beyond plan: pending. 1.9km over the 10km plan. Asked Jack what the extra was before
  calling it beyond plan (cool-down, route, or an extension).
- Review: The easiest long run yet: HR 136 against 145 last week, at 6:12/km. HR stayed
  127–145 across the route, no drift. The new longest run of the block, ~19% over the
  recent longest (10.0km). The references flag single-run spikes as the best-evidenced load
  risk **[W]** but give no threshold, so that ~19% isn't judged here. Next morning's score
  is the check.

## [2026-10-10] review | 10 Oct long run: context
The extra 1.9km on the 10 Oct long run was the run home `[stated, 2026-10-10]`, so
`beyond_plan` resolved to none. Jack was hungover and tired on the day `[stated,
2026-10-10]`, yet HR ran the lowest of any long run (136). The 11 Oct morning score should be
read with the known alcohol effect in mind (`observations.md`). This replaces a note
mistakenly logged as a `rest` entry, removed at Jack's request.

## [2026-10-11] review | Left lateral foot pain flagged
Jack reports pain under the outside of the left foot on landing, 1/10. It hurts when
walking, isn't tender to press, has no swelling and no pain at rest or at night `[stated,
2026-10-11]`. First felt at the Sydney marathon (30 Aug), settled, and returned over the last
couple of days, in the week of the block's biggest running jump (~19 → ~25km, long run
11.9km). Added to `athlete.md` → Injury history. No diagnosis made here.

Plan agreed in principle: Session B goes ahead (no hopping). Before each run, walking must be
pain-free that morning. Stop the run if it worsens as it goes. A physio if walking pain lasts
beyond ~3–4 days, if it rises, if a tender spot on the bone appears, or if it keeps coming
back. It has now recurred once since the marathon.

## [2026-10-11] gym | Session B — Foundations wk3 (full gym)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 95
gym: full
session: B
reactive_level: 2
relative_effort: 13
```
- Planned: Warm-up (mobility round; tibialis raises 1×15; short-foot holds, single-leg balance, heel/toe walks 3×20s each; no pogos). Reactive L2: seated calf raise full range 3×12 @~35kg, 3s up / 3s down. Conventional deadlift ramp bar×10 → 50×5 → 70×3 → 85×1–2, then working 3×5 @~95kg RPE7, ceiling 100kg. Superset: standing calf raise both legs straight knee 3×10 @10–12.5kg DBs (both legs because of the left lateral foot pain; drop to bodyweight if foot >2/10) + DB press 3×8 @22.5kg. Superset: Copenhagen plank short lever 3×20–25s/side + barbell row 3×8 @~47.5–50kg. Cool-down.
- Done: Cycled to the gym. Warm-up as planned. Seated calf raise 3×12 @~35kg as planned. Deadlift ramp as planned, working 3×5 @100kg on a 20kg deadlift bar, no straps, grip held `[stated]`. Standing calf raise both legs 3×10 @15kg DB each hand (12.5kg not available). Bench press 3×8 @50kg (in place of DB press). Copenhagen plank 3×25s/side. Barbell row 3×8 @50kg. Cool-down. Left foot 1/10 through the loaded calf work, same as before the session `[stated]`.
  Strava: 95:02, relative effort 13, no exercise sets `[data, Strava activity 20545005703]`
- Beyond plan: none. Deadlift at the 100kg ceiling, not above it; calf DBs 15kg vs 12.5kg because of kit; bench for DB press is a listed option.
- Capacity: not reported.
- Review: Reactive Level 2 started: full-range seated calf raises replace the isometric holds, with the Achilles at 0/10 every recorded morning this week. Deadlift 3×5 @100kg without straps, up 10kg on 27 Sep with grip holding — better evidence than last time that grip keeps up with the legs at sets of 5. Second session this week where the working load went to the ceiling instead of the target (squat 90 vs 85 on 6 Oct): neither broke a rule, together they're the ceiling-becomes-target pattern from model §3. Next odd week holds deadlift at 100kg. The left foot didn't react to loaded double-leg calf raises — the most useful thing today showed about it. Copenhagen 25s/side, top of the range; long lever or longer holds become the next step. Barbell row 50kg matches the best on record (23 Aug). `duration_min` 95 may include the cycle to the gym; not confirmed.

## [2026-10-11] review | Week 3 summary
Written under week 3 in `blocks/2026-09-foundations.md`. In short:
- 5 of 6 sessions done; 25.4km of 26 planned; Achilles 0 all week.
- Easy-running HR is trending down at the same or faster pace.
- Squat 90kg and deadlift 100kg, both at their ceilings.
- Heel-raise baseline missed twice.
- Watch the left lateral foot.
- Next week holds volume and lift loads, and keeps pogos parked.

## [2026-10-11] review | Week 3 summary merged with Jack's claude.ai version
Jack pasted a week 3 summary drafted in claude.ai `[stated, 2026-10-11]`. Merged into the
block's week 3 summary. The claude.ai version added two points Claude Code missed: the week's
km came from fewer, longer runs (frequency was the goal), and lower the ceilings if week 4
lands on them again. Corrected in both versions: the heel-raise baseline timing. ≥72h after
Sunday's calf work makes Thursday 15 Oct the first fresh morning; Claude Code's "Tuesday" and
claude.ai's "Wednesday" were both short. Open for Jack: long run 9km (block) or 10–12km
(claude.ai).

## [2026-10-11] block | Week 4 schedule, Foundations
Agreed with Jack `[stated, 2026-10-11]`. Constraint: Swansea Monday–Wednesday. Four runs (easy
5km, easy 5km + strides, easy 5km as 2×2.5km to and from Thursday's gym or a Friday run, long
12km; ~27km) and Sessions A (Thursday or Friday) and B (Sunday). Heel-raise baseline Thursday
morning. Days stay open to moving, within the stated guardrails. Changes from the block's
week 4: long run 12km instead of 9km (Jack's call, against Claude's 10km cap), and easy runs
5km instead of 6km. Pogos stay parked for the foot; anchors held.

## [2026-10-12] run | Easy 5km — Foundations wk4 (Swansea)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 29
distance_km: 5.01
avg_pace: 5:39
run_type: easy
relative_effort: 18
```
- Planned: Easy 5km, Swansea, evening. Walking pain-free that morning before running (left foot rule).
- Done: 5.01km in 28:17 moving (28:41 elapsed), 5:39/km, avg HR 140, max 151, 29m gain, Swansea seafront and marina `[data, Strava activity 20557585841]`. Quite windy on the seafront `[stated]`. Fastest km 5:14 `[data]`.
- Beyond plan: none.
- Capacity: not reported.
- Review: On plan, and the pace sits in the easy band. HR 140 average is a few beats up on recent flat easy runs. The wind is the likely cause. Max 151 and a 5:14 km both suggest the pace spiked once, probably with a tailwind or on the bridge. On a windy day, run by effort into the wind, not pace. Left foot not reported today. Tomorrow's run needs the same walking check first.

## [2026-10-12] review | Correction to today's easy 5km review
The 12 Oct run review said HR 140 was "a few beats up on recent flat easy runs". The log says
otherwise: 137 at 5:34/km (6 Oct, 6km) and 141 at 5:41/km (8 Oct, 7.5km) `[data]`. HR 140 at
5:39/km is in line with those, wind or not. The spike reading (max 151, fastest km 5:14) stands.

## [2026-10-13] run | Easy 5km + strides — Foundations wk4 (Swansea)
```yaml
planned: yes
achilles_next_am: 1
beyond_plan: none
duration_min: 37
distance_km: 6.01
avg_pace: 5:57
run_type: strides
relative_effort: 13
```
- Planned: Easy 5km + strides 4–6×20s (full recovery), Swansea, evening.
- Done: Easy 5km, then 6×20s strides, then a slow jog to dinner `[stated]`. The whole activity was 6.01km in 35:47 moving (36:48 elapsed), 5:57/km, avg HR 133, max 162 `[data, Strava activity 20571957004]`. Best 5km within it was 29:41 (5:56/km) `[data]`. Strides peaked at 6.72 m/s (~2:29/km) `[data]`.
- Beyond plan: none. The extra ~1km is the strides and the jog to dinner, which served as the cool-down.
- Capacity: not reported.
- Review: The easiest run of the block by heart rate. HR 125–134 on every segment of the 5km, against 140 at 5:39/km yesterday. The strides were the top of the planned range (6) and fast, which is the point of them; max HR 162 came from those. Slower pace and lower HR is exactly what easy is for, and suggests last night's 140 was the wind. Left foot not reported. Wednesday is rest and travel, then the heel-raise baseline is first thing Thursday.

## [2026-10-13] review | Correction to today's easy 5km + strides review
The 13 Oct review called it "the easiest run of the block by heart rate". It isn't: an earlier
easy 5km averaged HR 126 at 6:28/km `[data]`. Today's 133 average includes the strides. Its
5km segments ran HR 125–134 at about 5:56/km. That is low for the pace, which is the useful
part.

## [2026-10-13] review | Calves tight, Achilles 0
Achilles 0/10 on the mornings of 11, 12 and 13 Oct `[stated, 2026-10-13]`, filled into the
10, 11 and 12 Oct entries. Calves tight today `[stated]`, after Sunday's loaded calf work
(seated 3×12 @~35kg, standing 3×10 @15kg) and two runs, the second with 6 strides. Jack
calls tomorrow (Wednesday) a rest day, which was already the plan.

Thursday's heel-raise baseline needs fresh calves. If they're still tight on Thursday
morning, move the baseline to the next fresh morning rather than record a depressed first
number. A baseline taken on tired calves would make every later test look like progress.

## [2026-10-14] gym | Session A — Foundations wk4 (home gym)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 63
session: A
relative_effort: 7
```
- Planned: Mobility warm-up only (no heel/toe walks, tibialis raises or bouncing, for the left foot). Front squat ramp bar×10 → 40×5 → 50×3 → 57.5×1, then working 3×5 @60–62.5kg RPE7, ceiling 65kg. Superset: Bulgarian split squat 3×8/leg @17.5kg + dead bug 3×8/side (trunk slot). Superset: banded march 3×30s/leg + pull-ups 3×5–8 (or DB row). Seated DB shoulder press 3×10 @16–17.5kg. Cool-down. No calf work. Moved from Thu/Fri to Wednesday, a planned rest day.
- Done: Warm-up done before planning; contents not reported. Front squat ramp as planned, working 3×5 @65kg `[stated]`. Bulgarian split squat 3×8/leg @18kg DBs (no 17.5kg at home), left foot fine throughout `[stated]`. Dead bug "good" `[stated]`. Pull-ups: max 4 reps wide grip `[stated]`; switched to 4×3 plus negatives or DB rows, what was done not reported. Banded march, shoulder press and cool-down: done, details not reported. No Strava activity, so no duration or relative effort.
- Beyond plan: none. Front squat 65kg is at the ceiling, not over it. 18kg vs 17.5kg is kit.
- Capacity: pull-ups 4 reps max, wide grip, bodyweight `[stated, 2026-10-14]`. First recorded number.
- Context: Left foot sore on a 20-minute walk this morning. Ankles and calves tight `[stated, 2026-10-14]`. Walking pain on 11 Oct and again today puts it at the physio threshold set on 11 Oct; Claude recommended booking one before Saturday's long run. Achilles score for this morning not given.
- Review: The foot didn't react to loaded split squats, after the same result with loaded calf raises on 11 Oct. Load is tolerated; walking and landing are what hurt it. Front squat working sets landed on the ceiling instead of the target for the third Session A running (85→90 back squat 6 Oct, now 65 front squat). Week 3's summary said lower the ceilings if week 4 does it again, so next week's plan takes that up. Session done on the Wednesday rest day, so Thursday and Friday are free for the run and the baseline.

## [2026-10-14] review | Correction to today's Session A review
Today's review said the squat landed on its ceiling "for the third Session A running". It's
the second. On 2 Oct the front squat was 3×5 @60kg, on target `[data, log]`. The run is 6 Oct
(back squat 90kg, ceiling) and 14 Oct (front squat 65kg, ceiling). Deadlift 100kg on 11 Oct
(Session B) also hit its ceiling. Across both anchors it's three sessions in a row.

## [2026-10-14] review | Session A details added
Jack confirms that everything not already reported in today's Session A was done as planned
`[stated, 2026-10-14]`:
- seated DB shoulder press 3×10, in the 16–17.5kg range (exact dumbbell not stated)
- banded march 3×30s/leg
- pull-ups 4×3 plus negatives or DB rows, as revised mid-session after the 4-rep max
- cool-down

## [2026-10-14] review | Shoulder press load and Achilles 1/10
Session A shoulder press was 3×10 @16kg `[stated, 2026-10-14]`, up from 15kg on 6 Oct.
Achilles 1/10 on the morning of 14 Oct `[stated]`, filled into the 13 Oct run (strides). It is
the first rise after three mornings at 0, with calves tight. The rule is two rising mornings
in a row. If 15 Oct is higher than 1, hold running volume and drop the next quality session
(strides). Keep the calf work.

## [2026-10-14] review | Session A on Strava
Session A uploaded after it was logged: 63:04, relative effort 7 `[data, Strava activity
20586954356]`. The 14 Oct gym entry's metrics block has no `duration_min` or
`relative_effort` because neither existed when it was written.

## [2026-10-17] run | Long 12km — Foundations wk4
```yaml
planned: yes
achilles_next_am: 2
beyond_plan: none
duration_min: 79
distance_km: 12.26
avg_pace: 5:54
run_type: long
relative_effort: 32
```
- Planned: Long 12km, natural easy pace. Go only if walking is pain-free that morning. Stop if the left foot worsens during the run.
- Done: 12.26km in 72:20 moving (79:21 elapsed), 5:54/km, avg HR 136, max 151, 94m gain, Victoria Park `[data, Strava activity 20619626306]`. Left foot fine; heels tight `[stated, 2026-10-17]`.
- Beyond plan: none.
- Capacity: longest run of the block, 12.26km against 11.87km on 10 Oct `[data]`.
- Review: Same average HR as last Saturday's long run (136), but 18 s/km faster (5:54 against 6:12) and 0.4km longer `[data]`. Still inside the easy band. The foot held up on the week's biggest number of landings, which was the main risk. Heels tight is new wording: if that means the Achilles, the next-morning score is the one that counts. Rule 7: two rising mornings in a row means hold volume and keep the calf work. Friday's 5km isn't on Strava, so the week has three runs, about 23km against 27km planned.

## [2026-10-18] run | Easy — to gym (Session B)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 16
distance_km: 2.76
avg_pace: 5:50
run_type: easy
relative_effort: 18
```
- Planned: Friday's easy 5km, moved to Sunday as 2×2.5km to and from Session B (the fallback agreed on 11 Oct and confirmed on 17 Oct). Only if the Achilles was ≤1 and walking was pain-free that morning.
- Done: 2.76km, 16:06 moving, 5:50/km `[data, Strava activity 20637650347]`. Left foot "painful" that morning, heel tight and tender `[stated]`. Achilles/ankle 2/10 that morning `[stated, 2026-10-18]`. How it felt on the run not reported.
- Beyond plan: none.
- Review: Both morning gates were failed: Achilles 2 (gate ≤1) and a painful foot (gate pain-free walking). The run went ahead anyway, which was Jack's call. Pace was easy.

## [2026-10-18] gym | Session B — Foundations wk4 (full gym)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 51
gym: full
session: B
reactive_level: 2
relative_effort: 8
```
- Planned (claude.ai version, the one followed): Mobility warm-up only (no heel/toe walks or tibialis raises, for the foot). Reactive L2 seated calf raise 3×12 @35kg. Trap-bar ramp bar×10 → 50×5 → 70×3 → 85×1–2, then working 3×5 @95kg RPE7, with 95kg also the ceiling. Superset: standing calf raise both legs 3×10 @15kg + DB press 3×8 @22.5kg. Superset: Nordic curl eccentric 3×3 + barbell row 3×8 @50kg. Cool-down. Claude Code's version set the target at 90kg under the 95kg ceiling; Jack followed claude.ai's.
- Done: Warm-up, seated calf raise, ramp and trap-bar 3×5 @95kg as planned `[stated]`. Standing calf raise 3×10 at **bodyweight**, the load dropped mid-session because the morning was tender and the foot painful. DB press 3×8 @22.5kg, Nordic curl 3×3, barbell row 3×8 @50kg, cool-down, all as planned `[stated]`. Strava 50:53, relative effort 8 `[data, Strava activity 20638540504]`.
- Beyond plan: none.
- Capacity: trap-bar 95kg × 3×5, up from 90kg on 4 Oct.
- Review: Trap bar at 95kg is the top of week 4's 90–95kg range. Setting the target equal to the ceiling made "on target" and "at the ceiling" the same thing. So this is the fourth anchor session in a row at its ceiling, not a break in the pattern. Standing calf load was reduced, not progressed, for the foot and the tender morning: the right call. Nordics went up one set; hamstring DOMS would show in 24–48h. The session itself didn't load the foot. The two runs either side did.

## [2026-10-18] run | Easy — home (Session B)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 15
distance_km: 2.61
avg_pace: 5:38
run_type: easy
relative_effort: 11
```
- Planned: second half of Friday's moved easy 5km.
- Done: 2.61km, 14:42 moving, 5:38/km `[data, Strava activity 20638580353]`. Run against the suggestion to walk home because of the foot. Jack's call `[stated]`, with a stop rule: foot >2/10 or worsening → walk. Foot during the run not reported.
- Review: The faster of the two legs, at the quick end of easy. Tomorrow morning's foot and Achilles scores show what the 5.4km cost.

## [2026-10-18] review | Week 4 summary
Written under week 4 in `blocks/2026-09-foundations.md`, merged from Claude Code and Jack's
claude.ai draft. In short:
- 6/6 sessions, with Friday's run moved to Sunday's runs to and from the gym. 28.6km of 27km.
  Long run 12.3km at HR 136.
- The foot is past the physio threshold.
- The baseline has been missed three times.
- Four anchor sessions in a row finished at their ceilings.
- Open for Jack: whether anchor targets equal their ceilings or sit 5kg under.

Corrections to the claude.ai draft:
- With the agreed titles, Sunday's runs stand in for Friday's (6/6, not 5/6).
- The Achilles score for 18 Oct was 2 `[stated]`, not a word.
- The trap bar was at its ceiling, not a break in the pattern.
- The baseline has been missed three times, not twice.
- The foot has recurred three times since Sydney, not "three times" counting Sydney.

## [2026-10-18] block | Anchor targets set equal to ceilings
Jack's decision `[stated, 2026-10-18]`: anchor targets equal their ceilings for the rest of
Foundations. That means back squat 90, front squat 65, deadlift 100 and trap bar 95. Claude
Code had recommended targets about 5kg under. Recorded in the week 4 summary. From here on, an
anchor that hits its number counts as on plan.

## [2026-10-18] block | Week 5 schedule, Foundations
Agreed with Jack `[stated, 2026-10-18]`. Constraint: travelling Monday. Four runs: easy 5km,
easy 4km, long 11km and easy 2×2.5km to and from Session B (~25km). No strides. Session A
Wednesday (back squat 90kg). Heel-raise baseline Thursday as its own session. Session B
Sunday (deadlift 100kg, Copenhagen longer lever). Pull-ups 5×3. Reactive L2 held. Changes
from the block's week 5: strides dropped, easy runs 5/4/5km instead of 5/5/6km. Every run
gated on pain-free walking that morning.

## [2026-10-19] ingest | Research pass 4: everyday nutrition
Run at Jack's request `[stated, 2026-10-19]`. New raw source `raw/research/04-everyday-nutrition.md`,
compiled to `references/evidence-nutrition.md`. The 2016 joint position statement (AND,
Dietitians of Canada, ACSM) was read in full. Morton 2018 rests on its abstract. REDs and
bodyweight noise rest on secondary summaries.

Takeaways:
- Protein 1.2–2.0 g/kg/day **[W]**. The muscle gain from extra protein flattens at ~1.6 g/kg
  **[W]**. Spread it at ~0.3 g/kg a feed **[I]**.
- Carbs scale with load: 3–5 g/kg light, 5–7 g/kg at ~1 h/day **[I]**. Jack's current training
  sits mostly in those two bands, not the endurance band `[inferred]`.
- If fat loss is wanted: base phase, slow (<1%/week), ~250–500 kcal/day under needs, protein
  up **[I]/[H]**.
- Day-to-day weight swings of 1–2 kg are noise. Compare weekly figures **[H]**.

## [2026-10-19] model | Food diary prototype, one week
Agreed with Jack `[stated, 2026-10-19]`: a one-week food diary, 19–25 Oct, kept in the
background in `food-diary.md`, not in this log. The aim is a sense check against fat gain.
Rough estimates are fine, with packet details when he has them. Weights come from the gym
scale. Bodyweight updated in `athlete.md` to 77–78kg `[stated]` (78.5kg on 18 Oct), which
differs from the earlier 75kg `[stated]` and Strava's 73kg `[data]`. Flagged for Jack. One
`review` entry to follow when the week is reviewed.

## [2026-10-19] model | Food diary entries go straight to main
Agreed with Jack `[stated, 2026-10-19]`: commits that only add or fill in daily entries in
`food-diary.md` push directly to `main`, prefixed `food:`, like session logs. `CLAUDE.md`
Commits section updated. Also recorded: the May 75kg was on the same gym scale `[stated]`, so
77–78kg now is a real gain of ~2–3kg (`athlete.md`). Daily energy estimate added to
`food-diary.md`, ~2,300–3,050 kcal by day type, ~2,550 average `[inferred]`.

## [2026-10-19] ingest | Apple Watch Move screenshot
From Jack `[stated, 2026-10-19]`, saved as `raw/history/apple-watch-move-2026-10-19.png`.
Active energy: 734 kcal/day over the last 90 days, 894 over the year to 19 Oct 2026 `[data]`.
Resting plus active gives ~2,450 kcal/day recently, within ~100 of the food-diary estimate.
New hypothesis in `observations.md`: the weight gained since May mostly comes from a
~160 kcal/day drop in movement, not from eating more `[inferred]`. The food diary tests it.

## [2026-10-20] gym | Session A — Foundations wk5 (full gym)
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: back squat 95kg over 90kg ceiling
gym: full
session: A
reactive_level: 2
duration_min: 81
relative_effort: 14
```
- Planned: Mobility warm-up only (foot). Back squat ramp bar×10 → 50×5 → 70×3 → 80×1–2, then 3×5 @90kg RPE7 (target = ceiling, agreed 18 Oct). Superset: Bulgarian split squat 3×8/leg @17.5–18kg + side plank 3×30s/side. Superset: banded march 3×30s/leg + pull-ups 5×3. Seated DB shoulder press 3×10 @16–17.5kg. Cool-down, light on calves (heel-raise baseline Thursday). Moved from Wednesday to Tuesday.
- Done: Cycled to the gym. Warm-up and ramp as planned. Back squat 3×5 @95kg — "fancied it and felt great" `[stated]`. Bulgarian split squat @17.5kg; banded march; pull-ups 3×4. Reaction plank challenge (plank, hit one of three buzzers as they light) in place of the side plank, score 103, "tired me out" `[stated]`. Shoulder press and cool-down not done. Cycled home. Not on Strava at the time of logging; duration and relative effort to be added when it uploads.
- Beyond plan: back squat 95kg over the 90kg ceiling — felt great on the day `[stated]`.
- Capacity: back squat 95kg × 3×5, the heaviest working sets on record (previous 90kg, 6 Oct). Pull-ups 3×4 at the reported max of 4.
- Review: First ceiling actually broken this block, two days after targets were set equal to ceilings. That decision only means something if it holds on good days (rule 4, model §3). Next odd week, back squat returns to 90kg; the 95kg is data, not a new floor. Pull-ups 3×4 matched the planned volume (12 reps) but took every set to failure, the thing 5×3 was meant to avoid. The reaction plank is a fair trunk-slot substitute (anti-extension) and counts as done. Shoulder press missed, so overhead push isn't done this week unless Session B adds it. No calf work beyond the warm-up, as needed for Thursday's baseline.

## [2026-10-20] review | Correction to today's Session A review
The review said 81 minutes was the longest Session A on Strava in this block. Wrong: the
22 Sep session was also 81 minutes, and 6 Oct was 77 `[data: Strava]`. Today's length is
normal for Session A, not a flag.

## [2026-10-21] run | Easy 5km — Foundations wk5
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: strides in last km
duration_min: 34
distance_km: 6.01
avg_pace: 5:38
run_type: strides
relative_effort: 18
```
- Planned: Easy 5km, no strides (dropped this week for the left foot). Moved from Tuesday to Wednesday after Session A moved to Tuesday.
- Done: 6.01km in 33:53 moving (34:17 elapsed), 5:38/km, avg HR 138, max 156, Victoria Park `[data, Strava activity 20678575433]`. Strides in the last km, on the way home. "All very comfortable, no pain anywhere" `[stated, 2026-10-21]`. Top speed 5.4 m/s (~3:05/km) `[data]`.
- Beyond plan: strides, which week 5 had dropped for the foot. The extra km was the run home and is inside the block's ±1km tolerance.
- Capacity: not reported.
- Review: The run itself was easy: HR 138 at 5:38/km is in line with recent easy runs, and the strides were relaxed rather than flat out (top speed 3:05/km against 2:29/km on 13 Oct). The foot gave no pain, the first clean report since 11 Oct. Still, strides were taken out on purpose, and this is the second time this week a session went past its plan on a good day (after the back squat on 20 Oct). No harm shows yet. Thursday's baseline and Friday's morning are the checks.

## [2026-10-22] review | Duplicate entries removed for 20 and 21 Oct
A second Claude Code session logged Session A (20 Oct) and the easy run (21 Oct) a second
time, with less detail. The dashboard matched the extra gym entry to Session B and the extra
run to Friday's 4km, so both showed as done. Removed the shorter duplicates with Jack's
agreement `[stated, 2026-10-22]` and kept the fuller entries. Facts only the duplicates held:
- Achilles 0 on the morning after the run (22 Oct) `[stated]`, filled into the run entry.
- Achilles 0 on 21 Oct morning `[stated]`.
- Session A moved to Tuesday in place of the easy 5km `[stated, 2026-10-20]`.
The review entry correcting the duplicate's "longest Session A" claim stays, as history.

## [2026-10-22] block | Week 5 Friday run 4km → 6km
Jack's call `[stated, 2026-10-22]`: Friday's easy run goes from 4km to 6km, so week 5 totals
~28km, matching week 4 (hold, not build). Conditions: skip it or cut it to 4km if the calves
are sore from Thursday's heel-raise baseline; easy pace, no strides. Third upward change in
week 5, after the back squat at 95kg and the strides on 21 Oct. Week 6 should be planned
closer to what Jack actually intends to run.

## [2026-10-23] run | Easy 6km — Foundations wk5
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 38
distance_km: 6.35
avg_pace: 6:01
run_type: easy
relative_effort: 31
```
- Planned: Easy 6km, no strides (changed 22 Oct from 4km). Skip it or cut it to 4km if the calves are sore from the heel-raise baseline.
- Done: 6.35km in 38:15 moving, 6:01/km, avg HR 143, max 151, Victoria Park `[data, Strava activity 20703728873]`. No strides `[data: top speed 4.68 m/s]`. How it felt, and whether the baseline was done on 22 Oct, not reported.
- Beyond plan: none. The extra 0.35km is inside the ±1km tolerance.
- Capacity: not reported.
- Review: Slower and harder than Wednesday's run over the same park. HR 143 at 6:01/km against 138 at 5:38/km two days earlier, and relative effort 31 against 18 for about the same distance `[data]`. Higher HR at a slower pace usually means tiredness, poor sleep, heat, stress or alcohol, rather than fitness going backwards. One run isn't a trend. Take it into Saturday: if HR sits above ~145 in the first 3km of the long run at easy pace, shorten it to 8–9km rather than push through.

## [2026-10-24] run | Long 11km — Foundations wk5
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 71
distance_km: 12.08
avg_pace: 5:36
run_type: long
relative_effort: 47
```
- Planned: Long 11km, natural easy pace, by the talk test. Shorten to 8–9km if flat in the first 3km or HR above ~145 while chatting (after a week of 5–6h sleep).
- Done: 12.08km in 67:42 moving (70:30 elapsed), 5:36/km, avg HR 141, max 160, Victoria Park and London Fields `[data, Strava activity 20709173271]`. Titled "Full of beans" on Strava. First lap of the park averaged HR ~134; the second lap ~142 at the same pace; max 160 near the end, through London Fields `[data, segments]`.
- Beyond plan: none. The extra 1.08km is at the edge of the block's ±1km tolerance.
- Capacity: fastest long run of the block. 5:36/km for 12km, against 5:54/km for 12.3km on 17 Oct and 6:12/km for 11.9km on 10 Oct `[data]`.
- Review: A strong run, and the first lap was properly easy at HR 134. Two flags. HR drifted about 8 beats from the first lap to the second at the same pace, and the finish pushed to 160. That's the shape of an easy run that turned into a steady one, after a week of short sleep. And it's 18 s/km faster than last week's long run and a km over plan. Not a problem on its own, but it's the fourth upward move this week (squat 95kg, strides, Friday 6km). Tomorrow morning's Achilles and foot scores show whether it cost anything.

## [2026-10-24] model | Agreed weeks go to Google Calendar
Agreed with Jack `[stated, 2026-10-24]`: pushing the week to his Google Calendar is now a
standard step of planning a week. Each session gets its own event, 18:00 by default, and Jack
moves them himself. A morning test keeps its morning slot. Plan changes update the matching
event. Added to `plan-training` (Weekly plans) and to the operations table in `CLAUDE.md`.

## [2026-10-24] model | Calendar events go on "Running"
Correction to the entry above, from Jack `[stated, 2026-10-24]`: training events go on his
"Running" calendar, not his primary "Life" one. `plan-training` updated.

## [2026-10-24] block | Week 6 planned: cutback and tests
Week 6 (26 Oct – 1 Nov) added to `blocks/2026-09-foundations.md`: rest Monday, 5k test
Tuesday, Session A Wednesday, heel-raise test Thursday, easy 4km Friday, threshold test
Saturday, Session B plus 2×2.5km Sunday. ~26km, no long run. Jack swapped the two run tests
(5k Tuesday, threshold Saturday) and runs to the gym only at weekends `[stated, 2026-10-24]`.
Also recorded in `athlete.md`: no physio access, and he won't book one `[stated, 2026-10-24]`,
so the repeated "book a physio" recommendation stops. Events created on the "Running" calendar.
Planned before the week 5 summary; whether the 22 Oct heel-raise baseline happened is not known.

## [2026-10-25] run | Easy — to gym (Session B)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 15
distance_km: 2.50
avg_pace: 5:57
run_type: easy
relative_effort: 16
```
- Planned: First half of the easy 2×2.5km to and from Session B.
- Done: 2.50km, 14:53 moving, 5:57/km `[data, Strava activity 20729590193]`. Third run in three days.

## [2026-10-25] gym | Session B — Foundations wk5 (full gym)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 56
gym: full
session: B
reactive_level: 2
relative_effort: 8
```
- Planned: Mobility warm-up. Reactive L2 seated calf raise 3×12 @35kg (fresh, before the anchor). Conventional deadlift ramp bar×10 → 50×5 → 70×3 → 85×1–2, then 3×5 @100kg RPE7 (target = ceiling). Superset: standing calf raise both legs 3×10 @15kg + seated DB shoulder press 3×10 @16kg (overhead push moved here after Tuesday's was missed). Superset: Copenhagen plank long lever 3×15–20s/side + barbell row 3×8 @50kg. Cool-down.
- Done: Mobility warm-up. Deadlift ramp and working 3×5 @100kg; first working set on a thick bar, grip struggled, switched to the thin deadlift bar and grip held `[stated]`. Seated calf raise 3×12 @35kg after the deadlift, not before — "same difficulty as last time" `[stated]`. Standing calf raise 3×10 @15kg. Seated DB shoulder press 1×10 @15kg, 2×10 @17.5kg (no 16kg; 15kg too easy). Copenhagen plank long lever, 3 holds/side as planned. Single-arm DB row 3×8/side @30kg (barbell unavailable). "Gym felt great" `[stated]` `[data, Strava activity 20729590176]`.
- Beyond plan: none. Order swap (calf raises after the deadlift) and kit swaps only.
- Capacity: first long-lever Copenhagen plank. Seated shoulder press 17.5kg × 10, up from 16kg on 14 Oct.
- Review: Deadlift held at 100kg, on plan. The grip finding sharpens: grip gave way on a thick bar at 100kg but held on the thin one. Grip limits depend on bar diameter, not just load. Until grip is trained deliberately, deadlifts go on the thin bar or with straps so sessions stay comparable. Reactive Level 2 holding at the same difficulty is right for a held week. Calf raises should go first next time, as reactive work is meant to be fresh.
- Questions raised (to build the model):
  - Heel-raise baseline — "I don't get it", won't do it as a separate morning session; will do it in a gym session `[stated, 2026-10-25]`. Answered: it's the only measure of whether the calf work is building capacity, and the only left/right comparison, with the left side the one in pain. Agreed change: the test moves to the start of Session A, after mobility, before anything else. Same slot every retest.

## [2026-10-25] run | Easy — home (Session B)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 14
distance_km: 2.51
avg_pace: 5:36
run_type: easy
relative_effort: 6
```
- Planned: Second half of the easy 2×2.5km to and from Session B.
- Done: 2.51km, 14:02 moving, 5:36/km `[data, Strava activity 20729590337]`. Left foot 1/10 during today's running, after a week with no pain `[stated]`.

## [2026-10-25] review | Week 5 summary
Written under week 5 in `blocks/2026-09-foundations.md`, from Jack's claude.ai draft:
- 29.5km over 5 runs. The Achilles and foot had their cleanest week of the block.
- Four upward moves on good days.
- Baseline missed for the fourth time.
- Foot 1/10 on the third run in three days.
- No physio, by Jack's decision.

Added from this session: the 5–6h sleep all week.

## [2026-10-25] block | Heel-raise test moves to the start of Session A
Jack won't do the heel-raise test as a separate morning session; he will in a gym session
`[stated, 2026-10-25]`. Changes:
- `tests.md`: the protocol's "When" becomes the start of Session A, after mobility, ≥72h
  after heavy calf work, the same slot every retest.
- Week 6: the test moves from Thursday morning to the start of Wednesday's Session A, and
  Thursday becomes rest.

## [2026-10-26] gym | Upper body, unplanned — Foundations wk6 (full gym)
```yaml
planned: no
beyond_plan: extra upper session on a rest day
duration_min: 43
gym: full
relative_effort: 4
```
- Planned: Rest (week 6 Monday).
- Done: DB press 3×12 @18kg. Seated DB chest press, dumbbells held at the centre and pushed up, 3×10 @16kg. Lat pulldown 3×12 @35lb. Cable biceps curl 3×12 @35lb. Pull-ups 3×4 `[stated]`. Strava 42:46, relative effort 4 `[data, Strava activity 20743034219]`. A free evening after a day at the desk; legs rested on purpose `[stated, 2026-10-26]`.
- Beyond plan: a whole extra session, on a rest day. Upper body only, so no running or calf cost.
- Capacity: pull-ups 3×4, the same as 20 Oct.
- Review: Low cost (relative effort 4) and the right body part to pick. It does overlap with Wednesday's Session A, which has pull-ups and a shoulder press, two days later. Wednesday should drop those two and keep its legs, trunk and tests. Pull-ups went to the 4-rep max again. 5×3 one short of max is what moves that number.

## [2026-10-27] block | Run tests split over weeks 6 and 7; block extended to 8 Nov
Jack's call `[stated, 2026-10-27]`: two race-effort runs in one cutback week was wrong.
Changes:
- The 5k test stays on Tue 27.
- The threshold test moves to week 7 (2–8 Nov), and Foundations ends 8 Nov.
- Sat 31 becomes an easy 10km with friends. Claude proposed the cap; Jack agreed.
- Fri 30 becomes 6km (the route).
- Wed 28: Session A drops pull-ups and the shoulder press after Monday's upper session.

Week 6 is now ~29km.

## [2026-10-24] model | Food diary extended to a one-month pilot
Jack's call `[stated, 2026-10-24]`: the food diary runs for a month, 19 Oct → 15 Nov, not one
week, to spot patterns. His social weeks vary: some weeks he goes out, some he doesn't, and
19–25 Oct was a quiet one `[stated]`. So week 1's lack of alcohol is not a change against the
12–18 Oct baseline, and the review compares like with like across the month. Short weekly
summaries; full review and recommendations after 15 Nov. `food-diary.md` header and
`index.md` updated.

## [2026-10-27] run | Easy 6km — Foundations wk6
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 38
distance_km: 6.40
avg_pace: 5:49
run_type: easy
relative_effort: 24
```
- Planned: Week 6's easy 6km (Friday's), run Tuesday. The 5k test moves to Friday because of work `[stated, 2026-10-27]`; that's a day swap, not a plan change.
- Done: 6.40km in 37:18 moving, 5:49/km, avg HR 140, max 145, Victoria Park, 12°C, light wind `[data, Strava activity 20756239119]`. "Easy, slow" `[stated]`.
- Beyond plan: none.
- Capacity: not reported.
- Review: A properly easy run. Max HR was only 5 beats above the average, so there was no drift and no surges, unlike Saturday's long run that finished at 160. It also leaves the legs fresh for Wednesday's heel-raise test, which needs no hard run the night before. If the 5k goes on Friday, Saturday's friends' run is capped at 8km and kept genuinely easy.

## [2026-10-28] test | Baseline battery, part 1 — Foundations wk6 (start of Session A)
- Conditions: start of Session A, after the mobility warm-up, before any other work (protocol agreed 25 Oct). ~72h after Sunday 25's calf work. Easy 6.4km the evening before (27 Oct). Socks, not barefoot, for knee-to-wall. No standard-conditions bodyweight taken. Metronome and video not reported.
- Heel raise to fatigue, single leg, box edge, full range: **L 40, R 43** reps `[stated]`. Symmetry 93% on reps (no height data, so reps only). No Achilles pain; ended on calf cramp `[stated]`.
- Knee-to-wall: **~6–10cm both sides, R possibly slightly further** — `[inferred]` estimate from two top-down photos at Jack's request, not a measurement. Not a usable baseline; retest with a tape measure.
- Single-leg balance, eyes closed, hands on hips: **≥60s** (hit the 60s cap) `[stated]`. Sides assumed both. Ceiling effect — the next retest needs a harder version (folded mat or 90s cap), recorded as a new test.
- Hanging knee raise: **10 reps, a floor, not a max** `[stated]`. Stopped because hanging hurt the arms — not the shoulder joint, the cause was hanging without a shoulder warm-up `[stated]`. Retest after a shoulder warm-up, or on the captain's chair; same set-up every time after that.
- Read: Left calf (the painful-foot side) isn't meaningfully weaker than the right (93% ≥ the 80–90% target), which makes calf weakness on that side less likely as the foot's driver `[inferred]`. 40+ reps each side is a solid capacity number. First real capacity data of the block: from here, calf progressions are judged on this as well as morning symptoms.

## [2026-10-28] gym | Session A — Foundations wk6 (full gym, test day)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 77
gym: full
session: A
reactive_level: 2
relative_effort: 10
```
- Planned: Mobility warm-up, then tests (heel raise, knee-to-wall, balance, hanging knee raise). Front squat ramp bar×10 → 40×5 → 50×3 → 57.5×1–2, then 3×5 @65kg RPE7 (target = ceiling). Superset: Bulgarian split squat 3×8/leg @17.5–18kg + suitcase carry 3×30–40m/side @24–30kg. Banded march 3×30s/leg. Cool-down. No pull-ups or press (Monday's upper session). No calf work beyond the heel-raise test.
- Done: Mobility warm-up, tests (see the test entry). Front squat ramp and 3×5 @65kg as planned. Bulgarian split squat @17.5kg. Suitcase carry, one 30kg DB, 20m per side. Banded march, yellow band. Cool-down `[stated]`. Strava 77:21, relative effort 10 `[data, Strava activity 20769456145]`.
- Beyond plan: none.
- Capacity: front squat 65kg × 3×5, on target.
- Review: Anchor on its number with nothing added, like the deadlifts on 18 and 25 Oct; only the 20 Oct squat has broken a ceiling since targets were set equal to them. Suitcase carry 20m is short of the 30–40m planned, so the trunk dose was light. New rule from today: shoulders get warmed up (band pull-aparts, scapular pulls, one light pulldown set) before any hanging work, after the dead hang hurt cold arms `[stated]`.

## [2026-10-28] review | tests.md: baseline part 1 filed
Filled the baseline column in `tests.md` from today's `test` entry:
- heel raise 40 / 43 reps (93% on reps)
- balance at least 60s, at the cap
- hanging knee raise at least 10, a floor rather than a max
- knee-to-wall not usable, to be retested with a tape

Still pending: the seated calf raise vs bodyweight, hop, 5k, threshold, easy pace at fixed HR, e1RMs and a standard-conditions bodyweight.

## [2026-10-30] block | 5k test to week 7, threshold to week 8; Foundations extended to 15 Nov
Jack is shattered `[stated, 2026-10-30]`. Changes:
- The 5k test moves to week 7 and the threshold test to week 8, so each hard run gets its own
  week.
- The block extends to 8 weeks, ending 15 Nov.
- Friday 30 becomes an easy ~7km in place of the test.

Week 6 is now all easy running, ~29km. Weeks 7 and 8 are still to be planned.

## [2026-10-30] run | 5k test — Foundations wk6 (brought forward)
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: 5k test in place of easy run
duration_min: 37
distance_km: 7.29
avg_pace: 4:47
run_type: test
relative_effort: 57
hard_km: 5.0
hard_min: 21.5
```
- Planned: Easy ~7km, in place of the 5k test, which had just been moved to week 7 because Jack was shattered.
- Done: 1km warm-up, 5k at race effort, cool-down `[stated]`. Whole activity 7.29km in 34:48 moving, avg HR 155, max 175, Victoria Park, 13°C, light wind `[data, Strava activity 20794837183]`. **Best 5k inside it: 21:28 (4:18/km)** `[data, Strava best effort]`. First mile 6:37 (4:07/km), second 6:52, then slower; fastest 1km 4:04 `[data]`. "Hard. The quick sudden pace gave me a stitch for the whole thing and I crumbled in the last km. Legs felt great, lungs couldn't handle it" `[stated]`. Tired, sore throat `[stated, 2026-10-30]`.
- Beyond plan: the 5k test, a week early, in place of an easy run, on a day Jack had called himself shattered.
- Capacity: 5k 21:28, the benchmark for this block. PB 17:55 (Jan 2025) `[data]`.
- Review: A fair benchmark under the conditions, but the conditions were poor: tired, a sore throat, a 1km warm-up (2km planned), and a start well faster than he could hold. The first mile was 4:07/km against an average of 4:18, so the last km was the slowest. Legs fine and lungs gone is what a big start does to aerobic fitness that hasn't been trained at speed for months. Easy running carries that base, and none of it is at 4:20/km. Next time: 2km warm-up, and the first km no faster than goal pace. Sore throat and tired: keep the next two days easy or off.

## [2026-10-31] block | 5k done in week 6; extra week kept; threshold stays in week 8
Jack ran the 5k test on 30 Oct (21:28), a week ahead of the 30 Oct reshuffle. Jack's call
`[stated, 2026-10-31]`: keep the extra week. Week 7 is a normal training week with no test,
the threshold test stays in week 8, and Foundations ends 15 Nov. The 5k result is filed in
`tests.md`, with its conditions: tired, sore throat, short warm-up, fast start.

## [2026-10-31] run | Easy 10km with friends — Foundations wk6
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 70
distance_km: 10.15
avg_pace: 5:59
run_type: long
relative_effort: 16
```
- Planned: Easy run with friends, up to 10km (block, changed 27 Oct). After the 5k test, Claude suggested 6–8km, or skipping it if the sore throat had spread.
- Done: 10.15km in 60:42 moving (69:30 elapsed, with stops), 5:59/km, avg HR 130, max 142, Victoria Park and the Olympic Park `[data, Strava activity 20802730385]`. "No pain at all" `[stated, 2026-10-31]`. Throat not reported.
- Beyond plan: none. 10km is the block's number; the 6–8km was a suggestion for the day after the 5k.
- Capacity: not reported.
- Review: The easiest run of the block by heart rate for its length: avg 130 and never above 142, at 5:59/km. Group pace held back as it should. No pain the morning after a race-effort 5k is the best foot news since it flared, and the hardest landing session of the block left nothing behind. Session B tomorrow: cycle rather than run if the throat is still sore.

## [2026-10-31] block | Week 7 schedule, Foundations
Agreed provisionally with Jack `[stated, 2026-10-31]`, before the week 6 summary (due after
Sunday's Session B). Normal training, no test, ~31km:
- easy 5km (Mon) and easy 5km + strides (Tue) in Swansea
- Wed rest
- Session A Thu or Fri (back squat 90kg)
- easy 4km Fri
- long run 12km Sat
- Session B Sun (deadlift 100kg), with 2×2.5km to and from the gym

Pushed to the Running calendar.

## [2026-11-01] run | Easy 6km, in place of Session B — Foundations wk6
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
duration_min: 38
distance_km: 6.30
avg_pace: 5:57
run_type: easy
relative_effort: 28
```
- Planned: Session B (trap bar 95kg, Nordic curl, seated calf raise test, hop test) + easy 2×2.5km to and from.
- Done: Session B skipped, "super hungover" `[stated, 2026-11-01]`. One easy run instead: 6.30km in 37:27 moving, 5:57/km, avg HR 142, max 149, Victoria Park `[data, Strava activity 20821330493]`.
- Beyond plan: none. The run covers the planned 5km of running to and from the gym, plus 1.3km.
- Capacity: not reported.
- Review: The run did what a hangover run should: steady, never above 149. HR 142 at 5:57/km sits about 10 beats above Saturday's 130 at 5:59/km, which is the alcohol, not lost fitness. Session B is missed for week 6, along with the seated calf raise test, which moves to Sunday 8 Nov. Alcohol is a known confounder for the Achilles (`observations.md`), so tomorrow's morning score should be read with that in mind.

## [2026-11-01] review | Week 6 summary
Written under week 6 in `blocks/2026-09-foundations.md`. In short:
- 5 of 6 planned items done; Session B missed (hangover). 30.1km over 4 runs.
- Achilles 0 and the foot pain-free through the 5k.
- Baseline part 1 and the 5k (21:28) done.
- The plan changed four times in the week.
- Alcohol hit two days in three weeks.
- The seated calf test moves to Sunday 8 Nov.

## [2026-11-02] run | Easy 5km, Swansea — Foundations wk7
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 32
distance_km: 5.10
avg_pace: 6:17
run_type: easy
relative_effort: 8
```
- Planned: Easy 5km, Swansea, evening. No strides.
- Done: 5.10km in 32:04, 6:17/km, avg HR 127, max 147, Swansea seafront, 10°C, NE wind `[data, Strava activity 20832681707]`. Achilles and foot "no pain at all" `[stated, 2026-11-02]`.
- Beyond plan: none.
- Capacity: not reported.
- Review: As easy as a run gets: HR 127 and relative effort 8. The Achilles and foot were clean the morning after the hangover run, so alcohol didn't show up this time. Tomorrow: easy 5km + 4–6 strides, the first strides since 21 Oct, relaxed and with full recovery.

## [2026-11-04] run | Easy 5km (strides planned), Swansea — Foundations wk7
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
duration_min: 33
distance_km: 5.88
avg_pace: 5:37
run_type: easy
relative_effort: 11
```
- Planned: Easy 5km + strides 4–6×20s, Swansea. Moved from Tuesday evening to Wednesday morning.
- Done: 5.88km in 33:00 moving, 5:37/km, avg HR 135, max 142, Swansea seafront, 06:11, 9°C `[data, Strava activity 20852531657]`. No strides; picked up the pace towards the end because he needed the toilet `[stated, 2026-11-04]`.
- Beyond plan: none.
- Capacity: not reported.
- Review: Still easy by heart rate (max 142) despite the faster finish. Strides not done: the second time in a row the planned dose of speed hasn't happened before the threshold test. No need to chase them. One relaxed set of 4 strides at the end of Friday's 4km would do the same job. Achilles score this morning not given.

## [2026-11-04] review | Correction to today's run review
Today's review said this was "the second time in a row" planned strides hadn't happened. That's
wrong. Weeks 5 and 6 had no strides planned, and the last strides were done, unplanned, on
21 Oct. Today is the first planned strides session missed since they came back.

## [2026-11-05] gym | Session A — Foundations wk7 (full gym)
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
duration_min: 96
gym: full
session: A
reactive_level: 2
relative_effort: 18
```
- Planned (claude.ai version, the one followed): Warm-up (mobility, tibialis raises 1×15, single-leg balance 3×20s), Level 2 pogos 2×10 (first time this block, gated on pain-free walking and Achilles ≤1), shoulder warm-up before hanging. Back squat ramp bar×10 → 50×5 → 70×3 → 80×1–2, then 3×5 @90kg RPE7 (target = ceiling). Superset: Bulgarian split squat 3×8/leg @17.5kg + side plank 3×30s/side. Superset: banded march 3×30s/leg + pull-ups 5×3. Seated DB shoulder press 3×10 @17.5kg. Cool-down. The block's week 7 plan had no pogos (parked for the foot since week 4); claude.ai brought them back on the day, gated.
- Done: Warm-up, shoulder warm-up, Bulgarian split squat 3×8/leg @17.5kg, side plank 3×30s/side, banded march 3×30s/leg, pogos 2×10 and cool-down all as planned `[stated, 2026-11-06]`; pogos done after the squats, not in the warm-up, so shoes could go back on, foot fine `[stated]`. Back squat ramp bar → 60×5 (20kg plates, less faff than 15s) → working 3×5 @90kg, "breezy and comfortable" `[stated]`. Pull-ups 4×3. Seated shoulder press dropped — "I just wanted to go home" `[stated]`. Strava 95:44, relative effort 18 `[data, Strava activity 20875196715]`.
- Beyond plan: none.
- Capacity: back squat 90kg × 3×5, felt well under RPE7 ("breezy"); pull-ups 4×3, one rep under max every set.
- Context: "Achilles no longer hurts ever, foot also fine" `[stated, 2026-11-06]`.
- Review: The first pogos of the block, a step up the reactive ladder, with no foot or Achilles reaction the day after. A breezy 90kg squat held at 90kg is what targets equal to ceilings is for: the 20 Oct 95kg stays the exception. Pull-ups were done the right way (sets of 3, one short of max), one set short of five. The overhead press has now been dropped in two of the last three Session As (20 Oct, 5 Nov), at the end of a long session — see the model change. Relative effort 18 is the highest for any gym session this block. 96 minutes is the second longest, after Session B on 4 Oct (101).

## [2026-11-06] model | Session A order: press into superset 1, nothing that matters goes last
Jack's call `[stated, 2026-11-06]`. The seated DB shoulder press was dropped at the end of a
long session in two of the last three Session As (20 Oct; 5 Nov: "I just wanted to go
home"). New order:
1. Anchor.
2. Bulgarian split squat + DB shoulder press.
3. Banded march + trunk.
4. Pull-ups on their own, after the shoulder warm-up.
5. Cool-down.

Target ≤75 min, within the model's 45–75 min (§6). Rule: nothing that matters goes last.
Updated the Session A template in `blocks/2026-09-foundations.md` and the `programme-session`
skill, and rebuilt its zip.

## [2026-11-06] run | Easy 6km — Foundations wk7
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: 2km extra
duration_min: 34
distance_km: 6.06
avg_pace: 5:31
run_type: easy
relative_effort: 21
```
- Planned: Easy 4km, with 4 optional relaxed strides at the end.
- Done: 6.06km in 33:28 moving, 5:31/km, avg HR 141, max 152, Victoria Park `[data, Strava activity 20886209216]`. No clear strides in the data `[data]`.
- Beyond plan: 2km over the planned 4km. That's outside the block's ±1km tolerance, though 6km is Jack's usual route `[stated, 2026-10-22]`.
- Capacity: not reported.
- Review: Easy by HR, but at the quick end of the band (5:31/km), the day before the long run. The plan said 4km so that Saturday's 12km started fresh. If 6km is the real distance on a Friday, it should go in the plan as 6km.

## [2026-11-07] run | Long 12km — Foundations wk7
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: steady not easy
duration_min: 69
distance_km: 12.19
avg_pace: 5:30
run_type: long
relative_effort: 66
```
- Planned: Long 12km, easy (5:30–6:00/km or slower). Ease off if HR climbs past ~145 at easy pace. No faster finish.
- Done: 12.19km in 67:03 moving (68:51 elapsed, with stops), 5:30/km, avg HR 146, max 167, central London: Hackney, the City, the South Bank, Tower Bridge `[data, Strava activity 20892198686]`. Sections through Broadway Market and Goldsmith's Row ran at ~4:25–4:40/km with HR 151–159 `[data, segments]`. Fastest 1km 4:44, fastest mile 7:59 `[data]`.
- Beyond plan: run as a steady run, not an easy one.
- Capacity: not reported.
- Review: The hardest run of the block by relative effort: 66, more than the 5k test (57). The average HR of 146 was over the 145 cap, with stretches at near-threshold pace. It was the long run for distance, but the effort was a steady-to-tempo session, four to five days before the threshold test. The foot and Achilles mornings will show whether it cost anything. For the test: keep Monday to Wednesday genuinely easy, or the test measures this run's fatigue rather than fitness.

## [2026-11-07] review | Corrections to the 6 and 7 Nov run entries
- **6 Nov, easy 6km:** the "2km extra" against a planned 4km was a planning error, not
  over-running. Jack's easy routes are 5 or 6km and there is no 4km route `[stated, 2026-10-22,
  repeated 2026-11-07]`. Claude kept planning 4km anyway. The run was as intended; read its
  `beyond_plan` as none. Now recorded in `athlete.md` → Constraints, so plans use 5 or 6km.
- **7 Nov, long 12km:** Jack says it was "easy with a quick end" `[stated, 2026-11-07]`. The
  data agrees that the fast stretches (Broadway Market, Goldsmith's Row, ~4:25–4:40/km, HR
  151–159) were at the end of the run. The original review called the whole run "steady to
  tempo", which overstated it. Read its `beyond_plan` as "quick finish": the plan said no
  faster finish. One thing the data shows that the account doesn't: HR averaged 150–153
  through the slow, stop-start South Bank section in the middle, so the overall average (146)
  and relative effort (66) were high. Possibly crowds and stops. Not a fitness claim either
  way.

## [2026-11-07] review | 7 Nov long run: HR from hills, stairs and heat
Jack: HR was high because of hills and because he got very hot `[stated, 2026-11-07]`. The
splits agree `[data, Strava streams]`:
- 0–4.5km: HR 133–145 at ~5:15/km, flat.
- 5–8km: HR 150–162 through the river section, with bridges, steps and climbs back up from
  the Thames (altitude down to ~6m and back up), stop-start.
- 8–11km: HR 141–148.
- Last ~1km: HR 151–163, the quick finish.

So it was an easy run made harder by terrain and heat, with a quick end. It wasn't a steady
run. Claude explained the HR without asking first. The `review-training` skill now says to
check the splits and ask Jack before writing a cause into a review `[stated, 2026-11-07]`.

## [2026-11-08] run | Easy — to gym (Session B)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 14
distance_km: 2.50
avg_pace: 5:36
run_type: easy
relative_effort: 14
```
- Planned: First half of the easy 2×2.5km to and from Session B.
- Done: 2.50km, 14:00 moving, 5:36/km `[data, Strava activity 20911338968]`.

## [2026-11-08] gym | Session B — Foundations wk7 (full gym)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 70
gym: full
session: B
reactive_level: 2
relative_effort: 10
```
- Planned: Warm-up. Seated calf raise test, which was taken out on the day because of DOMS from the week's load `[stated, 2026-11-08]`. Reactive L2 seated calf raise 3×12 @35kg, 3s up / 3s down. Pogos 2×10, only if landing felt fine. Deadlift ramp bar×10 → 60×5 → 80×3 → 90×1, then 3×5 @100kg on the thin bar or with straps (target = ceiling). Superset: seated DB shoulder press 3×10 @17.5kg + single-arm DB row 3×8/side @30kg. Superset: Copenhagen plank long lever 3×20s/side + bench press 3×8 @50kg. Cool-down.
- Done: Everything as planned except the pogos, which were skipped `[stated, 2026-11-08]`. Deadlift 3×5 @100kg. Strava 70:14, relative effort 10 `[data, Strava activity 20912856337]`.
- Beyond plan: none.
- Capacity: not reported.
- Review: The first Session A or B under the new ≤75 min target, and it came in at 70. The shoulder press, missed on Thursday, got done here, so upper push is covered for the week. Deadlift held at 100kg, on plan. Skipping the calf test was right: a max on sore calves would have set a low baseline. It moves to week 8's Session B.

## [2026-11-08] run | Easy — home (Session B)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 14
distance_km: 2.51
avg_pace: 5:44
run_type: easy
relative_effort: 6
```
- Planned: Second half of the easy 2×2.5km to and from Session B.
- Done: 2.51km, 14:22 moving, 5:44/km `[data, Strava activity 20912856343]`.

## [2026-11-08] review | Week 7 summary
Written under week 7 in `blocks/2026-09-foundations.md`. In short:
- 6/6 sessions, two partial. 34.2km against ~31 planned, mostly a planning error (a 4km run
  with no route).
- Achilles 0 all week; first pogos, no reaction.
- The calf test moves to week 8 (DOMS).
- Strides missed.
- Week 8 is the test week, then the block review.

## [2026-11-09] run | Easy 6km — Foundations wk8
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 37
distance_km: 6.15
avg_pace: 5:55
run_type: easy
relative_effort: 18
```
- Planned: Week 8, the test week, was proposed on 8 Nov but not yet agreed, and Session A Monday was in the proposal. Jack ran instead and moved Session A to Friday `[stated, 2026-11-11]`.
- Done: 6.15km in 36:20 moving, 5:55/km, avg HR 138, max 153, Victoria Park `[data, Strava activity 20925617128]`.
- Beyond plan: none.
- Review: Easy, as easy should be.

## [2026-11-10] run | 6km, morning — Foundations wk8
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 32
distance_km: 5.80
avg_pace: 5:20
run_type: easy
relative_effort: 30
```
- Planned: Optional easy 5km Tuesday morning (proposal).
- Done: 5.80km in 30:58 moving, 5:20/km, avg HR 144, max 155, Wapping and the Tower: canal, basin, river path `[data, Strava activity 20929988589]`. Several stretches ran at ~4:30–4:45/km `[data, segments]`.
- Beyond plan: none recorded yet; the run type waits on Jack.
- Review: Numbers only for now. It was quicker than the easy band (5:30–6:00/km), with relative effort 30. What the run was (a run to work, a planned steady run, a race against time) is waiting on Jack's answer, per the ask-first rule.

## [2026-11-11] review | 10 Nov run: team run, comfortable
The 10 Nov run (5:20/km, HR 144) was an ad hoc run with Jack's work team, at a comfortable
pace, "really nice" `[stated, 2026-11-11]`. It was social and comfortable, not a session. They
may do it more often; nothing is committed yet `[stated]`. If it becomes regular, it goes into
the plan as one of the week's easy runs.

## [2026-11-11] block | Week 8 schedule, Foundations (test week)
Agreed `[stated, 2026-11-11]`:
- Mon and Tue easy 6km (both done).
- Wed rest.
- Thu threshold test 3×10min.
- Fri Session A with the knee-to-wall and hanging knee raise retests.
- Sat long 10km (8km to hold nearer 30km).
- Sun Session B with the seated calf raise test first, with 2×2.5km to and from.

~37km. The block review follows.

## [2026-11-12] run | Easy 6km with the work team — Foundations wk8
```yaml
planned: no
achilles_next_am: pending
beyond_plan: extra run with work team
duration_min: 33
distance_km: 5.96
avg_pace: 5:29
run_type: easy
relative_effort: 23
```
- Planned: Threshold test in the evening. A morning run wasn't in the plan.
- Done: Ran with the work team again in the morning `[stated, 2026-11-12]`. 5.96km in 32:37 moving, 5:29/km, avg HR 142, max 153, Wapping and the canal `[data, Strava activity 20957191228]`.
- Beyond plan: an extra team run. The threshold test moves to Saturday, in place of the long run `[stated, 2026-11-12]`.
- Review: Comfortable by HR (max 153) and the second team run this week. Taking the threshold test off a day that already had a run is the right call.

## [2026-11-12] block | Threshold test moves to Saturday, inside the long run
Jack's call `[stated, 2026-11-12]`, after an unplanned team run on Thursday morning.
Saturday's long run becomes ~10km with the threshold test inside it (same protocol). Thursday
is the team run. Week 8 is ~33km.

## [2026-11-13] gym | Session A — Foundations wk8 (full gym)
```yaml
planned: partial
achilles_next_am: pending
beyond_plan: none
duration_min: 63
gym: full
session: A
reactive_level: 2
relative_effort: 10
```
- Planned: Warm-up. Retests: knee-to-wall (tape measure) and hanging knee raise (after a shoulder warm-up). Front squat ramp, then 3×5 @65kg (target = ceiling). Superset: Bulgarian split squat 3×8/leg @17.5kg + seated DB shoulder press 3×10 @17.5kg. Superset: banded march 3×30s/leg + dead bug 3×8/side. Pull-ups 5×3. Cool-down. No calf work; the threshold test is tomorrow.
- Done: Warm-up. Retests not done. Front squat 3×5 @65kg, Bulgarian split squat and shoulder press as planned. Banded march, each leg done back to back rather than supersetted. Then had to go home: dead bug, pull-ups and cool-down not done `[stated, 2026-11-13]`. Strava 62:54, relative effort 10 `[data, Strava activity 20975848530]`.
- Beyond plan: none.
- Capacity: front squat 65kg × 3×5, on target.
- Review: The new Session A order did its job on its first test. The session was cut short, and what got dropped was the cheap end (trunk, pull-ups). The anchor, the split squats and the shoulder press, which had been dropped twice before, all got done. The knee-to-wall and hanging knee raise retests are still outstanding. Knee-to-wall takes two minutes at home with a tape measure; the hanging knee raise can go into Sunday's warm-up.

## [2026-11-14] run | Threshold test 3×10min, with Luka — Foundations wk8
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 70
distance_km: 13.63
avg_pace: 5:09
run_type: threshold
relative_effort: 76
hard_km: 6.8
hard_min: 30
```
- Planned: Threshold test inside a ~10km run: 2km warm-up, 3×10min "comfortably hard" (RPE 6–7), 2min jogs, easy to ~10km. Flat loop.
- Done: 3km warm-up, 3×10min with Luka, "all around 4:40–4:50", talking the whole time; coffee, then jogged home `[stated, 2026-11-14]`. Whole activity 13.63km in 70:17 moving (102:46 elapsed, with the café stop), avg HR 147, max 167, Victoria Park, −1°C `[data, Strava activity 20981399669]`. Rep section on Strava: segments on the second loop ran at ~4:16–4:30/km with HR 153–166, rising through the reps; fastest 1km 4:23, fastest mile 7:09 `[data, segments, best efforts]`.
- Beyond plan: none. ~10.8km before the café plus ~2.8km jogging home.
- Capacity: see the test entry.
- Review: Numbers only, pending Jack. The stated pace (4:40–4:50, talking throughout) and the GPS segments (~4:20–4:30, HR into the 160s) don't match. Per the ask-first rule, not resolved yet.

## [2026-11-14] test | Threshold 3×10min — baseline (Foundations wk8)
- Conditions: Saturday morning, −1°C, Victoria Park loop (flat), with a partner (Luka), talking. 3km warm-up instead of 2km. Two team runs earlier in the week (10 and 12 Nov), Session A the day before (front squat 65kg).
- Result `[stated]`: 3×10min at ~4:40–4:50/km, conversational.
- Result `[data, Strava segments]`: rep sections ~4:30 → ~4:25 → ~4:20/km, HR ~153 → ~160 → ~166 by the end of rep 3. Max 167.
- **Conflict, flagged:** `[data]` contradicts `[stated]` on pace and on effort. Possible causes: the watch's live pace reading differently from the GPS track, segment boundaries spilling into the jogs, or a wrist HR reading high in the cold. To be asked, not picked. `tests.md` is filled once Jack has answered.

## [2026-11-14] review | Threshold test reconciled
Jack: the reps were paced off Luka's watch, so 4:40 was the assumption, "likely faster to be
honest". Full sentences the whole time `[stated, 2026-11-14]`. The `[data]`/`[stated]`
conflict resolves as follows:
- **Pace:** the GPS segments stand, ~4:30 → 4:25 → 4:20/km `[data]`.
- **Effort:** conversational in full sentences `[stated]`. HR 153 → 166 `[data]`. Full
  sentences at that pace means it was at or below threshold. The HR may read high from a
  wrist sensor at −1°C, or the talk test may be generous with company `[inferred]`.
- **Read:** threshold is likely at or faster than ~4:25/km `[inferred]`. That's a good deal
  quicker than the ~4:45–4:55 estimated from the 30 Oct 5k (21:28). The 5k, run tired, ill
  and from a fast start, underestimated current fitness `[inferred]`. Filed in `tests.md` as
  a floor.
- **Next retest, to make it comparable:** own watch, lap button at the start and end of each
  rep, same loop, a 2km warm-up, and run solo or note the partner.

## [2026-11-14] review | Threshold test: recoveries were walked
Jack walked the 2-min recoveries between reps instead of jogging `[stated, 2026-11-14]`.
Walked recoveries make each rep a little easier than the protocol (jogged), so the baseline
is slightly flattering. Noted in `tests.md`. The next retest either walks again, so it's
comparable, or jogs and records the change as a new condition.

## [2026-11-15] test | Seated calf raise vs bodyweight — Foundations wk8 (start of Session B)
- Conditions: start of Session B, after a 5-min warm-up. The threshold test was the day before. Seated calf raise machine, full range. Bodyweight **79kg** on the gym scale `[stated, 2026-11-15]`.
- Ramp 35kg × 8 → 50 × 3 → 60 × 1 → 70 × 1, then singles: 75, 80, 85, **90kg**, which was the best clean single `[stated]`. Stopped when reps started to feel rushed.
- **Result: 90kg = 1.14× bodyweight.** That passes the ≥1.0× gate in `tests.md`, so Reactive Level 4 is no longer blocked by calf strength `[data]`.
- Hanging knee raise and knee-to-wall retests not done (50 minutes available) `[stated]`. They carry into the next block's week 1.

## [2026-11-15] gym | Session B — Foundations wk8 (full gym, calf test)
```yaml
planned: partial
achilles_next_am: pending
beyond_plan: trap bar 100kg over 95kg ceiling
gym: full
session: B
reactive_level: 2
duration_min: 57
relative_effort: 8
```
- Planned (50-min version, tests removed except the calf test): Warm-up. Seated calf raise test. Trap bar ramp, then 3×5 @95kg (target = ceiling). Superset: bench press 3×8 @50kg + single-arm DB row 3×8/side @30kg. Superset: Nordic curl eccentric 3×3 + Copenhagen plank 3×20s/side. Cool-down.
- Done: Calf test (see the test entry). Trap bar ramp 60 → 75 → 85, working 3×5 @**100kg**, "felt great and strong", after misreading the plan `[stated, 2026-11-15]`. Bench press and single-arm DB row done. Nordics, Copenhagen and cool-down not done: had to run home `[stated]`.
- Beyond plan: trap bar 100kg against a 95kg ceiling. It was a misread, not chasing a number `[stated]`.
- Capacity: trap bar 3×5 @100kg, the best on record (previously 95kg, 18 Oct), matching the conventional deadlift's 100kg. Seated calf raise 90kg single (1.14× BW).
- Review: The block's key gate is cleared: seated calf raise 90kg at 79kg bodyweight. Trap bar and conventional deadlift now sit at the same 100kg, which is a fair comparison for the block review's variant question. Cutting the session short dropped the cheap end again (Nordics, Copenhagen), as the new order intends. Ramp change agreed on the day: bar → 60kg (two 20s) → ~75 → ~85, to save reloading (model change, filed separately).

## [2026-11-15] model | Ramp sets start at 60kg (two 20s); baseline gates filed
- **Ramp:** Jack's request `[stated, 2026-11-15]`. The default anchor ramp becomes bar × 8–10
  → 60kg × 5 → ~75 × 3 → ~85 × 1–2 → working sets, with a ~90kg single at 100kg or more, so
  there's no reloading of small plates. Updated in `training-model.md` §8. Same job, faster
  to load.
- **`tests.md`:** seated calf raise 90kg = 1.14× bodyweight (79kg) filed. Both gates now pass;
  the knee-to-wall and hanging knee raise retests carry into the next block.

## [2026-11-15] run | Easy — to gym (Session B)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 14
distance_km: 2.55
avg_pace: 5:39
run_type: easy
relative_effort: 7
```
- Planned: First half of the easy 2×2.5km to and from Session B.
- Done: 2.55km, 14:24 moving, 5:39/km `[data, Strava activity 21001093900]`.

## [2026-11-15] run | Easy — home (Session B)
```yaml
planned: yes
achilles_next_am: pending
beyond_plan: none
duration_min: 17
distance_km: 2.56
avg_pace: 6:34
run_type: easy
relative_effort: 5
```
- Planned: Second half of the easy 2×2.5km to and from Session B.
- Done: 2.56km, 16:48 moving, 6:34/km `[data, Strava activity 21001093774]`. Gym Strava data (56:50, relative effort 8, activity 21001093771) added to the Session B entry.

## [2026-11-15] review | Week 8 summary and Foundations block review
Written in `blocks/2026-09-foundations.md`. Status set to `reviewed`. In short:
- ~94% of planned sessions done. 228km in 35 runs; 20 → 37km/week; long run 8 → 12km.
- Both test gates pass: seated calf raise 1.14× BW, heel-raise symmetry 93%.
- Threshold ~4:25/km, conversational; 5k 21:28.
- Achilles quiet throughout (peak 2), and the foot clear since 21 Oct.
- Variants lean towards back squat and trap bar.
- Proposals for the next block: weekly threshold, reactive progression, volume held, upper
  lifts tracked below legs, retests, enjoyment scored.

Next: plan the next block with Jack (`plan-training`).

## [2026-11-15] review | Block review corrected after Jack's read
Jack's points `[stated, 2026-11-15]`, applied to the Foundations review:
- Genuinely missed: 2 sessions (7 Oct run, 1 Nov Session B), not "3 of 47".
- Longest run 13.6km (14 Nov).
- Achilles: around 2/10 in the mornings at first, then settled and painless.
- No foot pain since 21 Oct.
- The 5k was bad pacing plus the first fast run in months.
- Added: why loads didn't go heavier.

Still under discussion (no model change yet):
- dropping the enjoyment score
- a trimmed test battery built on lifts
- weekly threshold with rotating types
- 30–40km/week
- a strength test at block end

A research pass on strength testing, threshold sessions and lifting progression is running.

## [2026-11-15] ingest | Research passes 5–7: strength testing, threshold sessions, lifting progression
Run at Jack's request `[stated, 2026-11-15]`. Web search, mostly abstracts. Files:
- `raw/research/05-strength-testing.md`
- `raw/research/06-threshold-sessions.md`
- `raw/research/07-lifting-progression.md`

Summaries added to `references/evidence-gym-pool.md` and
`references/evidence-endurance-structure.md`. Takeaways:
- A heavy triple with an estimated 1RM is a defensible strength test; a first-ever 1RM
  under-reads anyway.
- One weekly quality session, rotated for enjoyment.
- Threshold dose ~10% of weekly volume, by talk test or pace.
- Lift before running; ~24–48h from heavy legs to quality running.
- Progression: +2.5–5kg via the 2-for-2 rule under an RPE 7–8 ceiling.
- Pogo gate (seated ≥110% BW) already met at 114%.
- No running benefit from upper-body strength, which fits "legs first".

## [2026-11-15] model | Next-block rules: progression, quality, volume, Achilles, tests, enjoyment
Agreed with Jack `[stated, 2026-11-15]`, informed by research passes 5–7:
1. **Anchors** progress by the 2-for-2 rule under an RPE 7–8 cap: +2.5–5kg, with the ceiling
   moving with it. Upper lifts are tracked but rank below the legs. `training-model.md` §3, §6.
2. **Quality:** one session a week, rotating threshold-in-long-run, progression, cruise and
   tempo. Paced to current fitness, starting around 15–20 min of hard running and building to
   ~30, by talk test. §5.
3. **Volume:** no fixed maximum, rising sensibly. The long run grows by 1–2km at most past the
   4-week longest. High weeks drop an easy run. No scheduled cutbacks; lighter weeks by feel. §5.
4. **Achilles:** 0/10 for weeks, so watch it but don't let it dictate. The rules apply if it
   comes back. §7.
5. **Tests:** squat and deadlift heavy triple → estimated 1RM, seated calf max, 5k or
   threshold. The rest are retired. §12, `tests.md`.
6. **Enjoyment score** removed from the metrics block (`CLAUDE.md`, `review-training`).
   Rule 1 stays as a principle.

## [2026-11-15] block | Build planned (16 Nov → 27 Dec, 6 weeks)
- New block `wiki/blocks/2026-11-build.md`, Phase B, agreed by Jack `[stated, 2026-11-15]`. 6 weeks with Christmas as week 6; tests in week 5, before the holidays.
- Running: one rotating quality session a week (cruise intervals → progression → threshold in the long run → tempo → threshold retest), long run 12 → 16km within the spike rule, ~33–38km/week.
- Gym: anchors keep the odd/even rotation from 90/65/100/100 under the 2-for-2 rule. Accessories rotate: high-knee step-up alternates with Bulgarian split squat (odd/even), Jack likes BSS `[stated, 2026-11-15]`; standing overhead press, knee-drive hold + side plank, Reactive Level 3, single-leg calf, RDL new; Nordic, Copenhagen, bench, row, pull-ups kept.
- Week 1 schedule written with days as a default; Jack to move them. Plan to adapt as it goes `[stated, 2026-11-15]`.

## [2026-11-15] block | Build wk1 reshuffled for Swansea
- Swansea Monday and Tuesday; easy run Monday night, nothing Tuesday evening `[stated, 2026-11-15]`. Tuesday rest, cruise intervals Wednesday, Session A Thursday. Rest of the week unchanged, ~35km.

## [2026-11-15] model | Quality runs banded by their reps, not their average
- The dashboard put the whole 14 Nov threshold run (13.63km at 5:09 average) in the grey band. Jack: no laps on the watch, so recognise the hard session and split it `[stated, 2026-11-15]`.
- New optional run fields `hard_km` and `hard_min`, measured by Claude from the Strava pace stream. The dashboard bands the reps at their own pace and the rest at its own. Rule added to `CLAUDE.md` and `review-training`, and late-filling the two fields is allowed like the other Strava fields.
- 14 Nov filled in: 3×10min reps at ~4:30, ~4:25, ~4:20/km → ~6.8km in 30min, hard. Rest 6.8km in ~40min at ~5:55/km, easy `[data, Strava stream and segments]`.

## [2026-11-15] model | Quality reps count as hard, whatever their pace
- Jack: quality sessions will have reps in the grey pace range, but they shouldn't show as grey, because the purpose was quality `[stated, 2026-11-15]`. The dashboard now puts `hard_km` in the hard band regardless of pace; the rest of the run is still banded by its own pace. Grey now means drift on runs meant to be easy or steady. Follows the entry above.

## [2026-11-15] model | Dashboard body map replaces the Achilles card
- New page `wiki/body-map.md`: nine rows (shoulder, grip, bench and row, hip flexors, squat and deadlift, knee, calf, Achilles, left foot), each restating a claim from `athlete.md`, `tests.md` or `observations.md` with its provenance tag. Nothing new asserted `[stated, 2026-11-15]`.
- The dashboard reads it and draws a body diagram with arrows to each callout; selecting one shows its detail and tags. The Achilles callout keeps the live morning score, the Hold rule, the 14-day sparkline and the three Achilles rules.
- The only `[inferred]` row is the "mid-portion" reading, labelled as such. Sides are not recorded except the left foot, so markers show region, not side.

## [2026-11-15] model | 5k test is a test, not a race
- Jack: the 30 Oct 5k test should count as hard, not race; `race` is reserved for genuine races `[stated, 2026-11-15]`. New `run_type: test` for time trials and benchmarks.
- 30 Oct entry edited in place at Jack's request: `run_type` race → test, plus `hard_km: 5.0` and `hard_min: 21.5` (the 21:28 best 5k inside the activity `[data, Strava best effort]`). The dashboard now shows the 5k as hard and the warm-up and cool-down by their pace, and no longer marks a race that week.

## [2026-11-16] run | Easy 6km, Swansea — Build wk1
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 39
distance_km: 6.24
avg_pace: 6:11
run_type: easy
relative_effort: 17
```
- Planned: Easy 6km + strides 4–6×20s, Swansea, evening.
- Done: Two Strava activities `[data, Strava 21012537208 and 21013214629]`. 18:32: 5.41km in 34:46 moving, 6:25/km, 29m gain. 20:06, about an hour and a half later: 0.82km home in 3:50, 4:39/km. Rain, wind 23–29km/h from the east, feels like 0–(−1)°C `[data, Strava weather]`. Very stormy, stomach "a bit funny" `[stated, 2026-11-16]`. The 0.82km home was the strides `[stated, 2026-11-16]`.
- Beyond plan: none.
- Capacity: not reported.
- Review: As planned, in a storm with a dodgy stomach. The first 5.4km was comfortably easy; the strides went into the run home. Wednesday's cruise intervals only go ahead if the stomach is back to normal.
- Corrected 2026-11-16: planned partial → yes, "no strides" → strides done on the run home (Jack). See the correction entry below.

## [2026-11-16] review | Correction: Swansea run did include strides
- Corrects the 16 Nov run entry. The 0.82km home at 4:39/km was the strides `[stated, 2026-11-16]`, not a run without them. So the session was effectively as planned (6km + strides). The entry's `planned: partial` and "no strides" lines stand as written, and this entry supersedes them.
- Wind: Strava's weather for the two activities gives 23–29km/h from the east, rain, feels like 0 to −1°C `[data, Strava weather]`. That's a fresh breeze from the nearest station; gusts in a storm would be higher. Fair to call it a lot.

## [2026-11-16] model | Jack's corrections are made in place
- Jack: allow the log to be edited after the fact with his corrections `[stated, 2026-11-16]`. His corrections now change the entry itself, with a closing `Corrected <date>:` line saying what changed. Claude's own errors still get a new entry. Rule in `CLAUDE.md` and `review-training`.
- Applied to the 16 Nov Swansea run: planned partial → yes, strides done.

## [2026-11-18] run | Easy 5km in place of cruise intervals — Build wk1
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
duration_min: 30
distance_km: 5.51
avg_pace: 5:25
run_type: easy
relative_effort: 22
```
- Planned: Cruise intervals ~7km: 2km warm-up, 4×5min at threshold effort, 1min jog, cool-down.
- Done: Relaxed 5km instead, after a few pints `[stated, 2026-11-19]`. 5.51km in 29:51 moving, 5:25/km, 11m gain, London, 20:02 `[data, Strava 21039234221]`.
- Beyond plan: none. Quality session not done.
- Capacity: not reported.
- Review: Right call not to do intervals after pints. "Relaxed" ran at 5:25/km, just quicker than the 5:30 easy band; numbers only. The week's quality session is still to place.

## [2026-11-19] model | Anchors progress by effort, not 2-for-2
- Jack asked why his squat wasn't going up `[stated, 2026-11-19]`. The 2-for-2 rule needs the last set to beat the rep target by 2, but sets are fixed at 3×5, so it could never trigger. Back squat held at 90kg since 6 Oct despite 95kg "felt great" (20 Oct) and 90kg "breezy" (5 Nov) `[data, log]`. Claude's design error.
- New rule, agreed `[stated, 2026-11-19]`: every working set RPE 7 or easier → add 2.5–5kg next time (1–2.5kg upper body); any set RPE 8+ holds. `training-model.md` §6 and the Build block updated.

## [2026-11-19] block | Build wk1: intervals to Friday, back squat up
- Cruise intervals move from Wednesday (relaxed 5km instead) to Friday, replacing the easy 5km `[stated, 2026-11-19]`.
- Today's back squat: 2×5 @95kg, then 100kg × 5 as the last set if both 95s felt RPE 7 or easier `[stated, 2026-11-19]`.

## [2026-11-19] gym | Session A — Build wk1 (full gym)
```yaml
planned: partial
rpe: 7
achilles_next_am: 0
beyond_plan: none
duration_min: 89
gym: full
session: A
reactive_level: 3
relative_effort: 11
```
- Planned: Back squat ramp (bar → 60 → 75 → 85 → 90), then 95×5, 95×5, 100×5 (100 only if both 95s RPE ≤7). High-knee step-up 3×8/leg + standing overhead press 3×6–8 (new). Knee-drive hold 3×20s/side + side plank 3×30s/side. Pull-ups 5×3 after a shoulder warm-up.
- Done: Back squat 95×5, 95×5, 100×5; squats "good", 100 "felt good", RPE 7 `[stated, 2026-11-19]`. High-knee step-up 3×8/leg @2×12.5kg DBs; arms fatigue before legs `[stated]`. Standing overhead press 3×8 @30kg bar `[stated]`. Pull-ups 3×3 `[stated]`. Warm-up, knee-drive hold, side plank and cool-down: not reported. Bodyweight 78.6kg `[stated, 2026-11-19]`. Strava: 89 min, relative effort 11 `[data, Strava 21051794397]`.
- Beyond plan: none. 100kg top set was pre-agreed.
- Capacity: back squat 100kg × 5 at RPE 7, the heaviest working set on record (previous 95kg × 3×5, 20 Oct). Overhead press 30kg × 3×8, first record.
- Review: Partial only because pull-ups were 3×3, not 5×3. The new rule moves the back squat to 100kg 3×5 in week 3, and the press to 32.5kg. Step-ups: Jack wants to see how heavy they go `[stated, 2026-11-19]`. Two dumbbells, +2.5kg each when every set is RPE ≤7 (2×15kg next); goblet hold at the same total once grip gives out first; Bulgarian split squat if that stops working. The 89 min on Strava includes cycling to and from the gym `[stated, 2026-11-22]`, so the session itself was within target. Cruise intervals tomorrow.
- Corrected 2026-11-22: duration includes the cycle there and back (Jack), not an over-long session. Pull-ups were short because they come at the end and he wanted to go home `[stated, 2026-11-22]`.

## [2026-11-19] block | Build: step-up progression path
- Step-ups stay and progress by load: two dumbbells (2×12.5kg on 19 Nov), +2.5kg each when every set is RPE ≤7; goblet hold at the same total once grip fails before the legs; Bulgarian split squat if that stops working `[stated, 2026-11-19]`. Session A line in the Build block updated.

## [2026-11-20] block | Build wk1: cruise intervals into the long run
- Jack: do the intervals in the long run this week `[stated, 2026-11-20]`. Saturday 12km: 3km easy, 4×5min threshold effort, 1min jog, easy to 12km. Friday easy 5km or rest. Sunday Session B with pogos only, no box jumps. Week ~34km.

## [2026-11-20] run | Easy 6.5km — Build wk1
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 37
distance_km: 6.52
avg_pace: 5:43
run_type: easy
relative_effort: 18
```
- Planned: Easy 5km, or rest if legs heavy from Thursday's 100kg squat.
- Done: 6.52km in 37:17 moving, 5:43/km, 13m gain, London, 18:46 `[data, Strava 21062645915]`.
- Beyond plan: none.
- Capacity: not reported.
- Review: Easy pace, in the band. 1.5km over the 5km planned; numbers only. Long run with cruise intervals tomorrow.

## [2026-11-21] run | Long run with 4×5min cruise intervals, with Luka — Build wk1
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: 3km extra to get home
duration_min: 80
distance_km: 15.03
avg_pace: 5:21
run_type: long
relative_effort: 77
hard_km: 3.9
hard_min: 18
```
- Planned: Long 12km: 3km easy, 4×5min at threshold effort, 1min jog, easy to 12km. Ceiling 12km, each rep with one more in hand.
- Done: 4×5min efforts with Luka, jogged between; "talkable but got harder", around 4:30/km, the last one about 4:00; ran longer to get home, coffee stop at 13km `[stated, 2026-11-21]`. 15.03km in 80:26 moving (2:19:31 elapsed, with the café), 78m gain, London, 07:57 `[data, Strava 21068178157]`. Rep sections from the pace stream, ~4.3km onward: ~1.03km at ~4:49, ~0.93km at ~4:35, ~0.94km at ~4:26, then rep 4 a full 5min `[stated, 2026-11-21]`: ~0.98km, ~3 min at ~3:57 then eased for the terrain `[stated]`; ~3.9km in ~18 min in total `[data, Strava stream; Claude's measurement]`.
- Beyond plan: 3km over the 12km ceiling, to get home.
- Capacity: longest run of the year so far, 15.0km (previous 13.6km, 14 Nov) `[data, log]`.
- Review: Reps 1–3 match the plan and got quicker, ~4:49 → ~4:26. Rep 4 opened at ~4:00, quicker than the 21:28 5k pace (4:18/km); Jack: a fun last one, "didn't kill me", warmed up and having fun `[stated, 2026-11-21]`. Above the cruise-interval effort, and his call. 15km is 3km over the agreed 12km, within the spike rule (+1.4km on the 4-week longest). Tomorrow's Session B stays pogos only.
- Corrected 2026-11-21: rep 4 was a full 5min, eased for terrain, not ~3min (Jack); hard_km 3.7 → 3.9, hard_min 17 → 18.

## [2026-11-22] run | Easy — to gym (Session B)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 15
distance_km: 2.55
avg_pace: 5:57
run_type: easy
relative_effort: 11
```
- Planned: Easy 2.5km to the gym.
- Done: 2.55km in 15:11, 5:57/km, 26m gain, 11:06 `[data, Strava 21083349800]`.
- Review: Easy, as planned.

## [2026-11-22] gym | Session B — Build wk1 (full gym)
```yaml
planned: yes
rpe: 8
achilles_next_am: 0
beyond_plan: none
duration_min: 62
gym: full
session: B
reactive_level: 3
relative_effort: 8
```
- Planned: Pogos 3×10 only (no box jumps, the day after a quality long run). Conventional deadlift ramp, then 3×5 @100kg. Single-leg standing calf raise 3×10/leg + seated calf raise 3×12 @45kg. Bench 3×8. Romanian deadlift 3×8 (new). Barbell row 3×8.
- Done: Ran to the gym. Conventional deadlift 3×5 @100kg, RPE 7–8 `[stated, 2026-11-22]`. Romanian deadlift @60kg `[stated]`, sets and reps not reported. Seated calf raise @45kg, "a decent workout" `[stated]`. Pogos, single-leg calf raise, bench, row, warm-up and cool-down: not reported. Strava: 62 min, relative effort 8 `[data, Strava 21083349871]`.
- Beyond plan: none.
- Capacity: Romanian deadlift 60kg, first record. Seated calf working load up from 35kg to 45kg.
- Review: Within the ceiling, under 75 min. Deadlift at RPE 7–8 holds at 100kg next odd week under the new rule (any set at RPE 8 holds). Seated calf at 45kg is the right sort of hard; keep it. RPE recorded as 8, the top of the stated range.

## [2026-11-22] run | Easy — home (Session B)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 13
distance_km: 2.38
avg_pace: 5:25
run_type: easy
relative_effort: 4
```
- Planned: Easy 2.5km home.
- Done: 2.38km in 12:54, 5:25/km, 12:24 `[data, Strava 21083349756]`.
- Review: Numbers only.

## [2026-11-22] review | Week 1 summary
- Build week 1 summary written in `wiki/blocks/2026-11-build.md`: all sessions done (quality moved into the long run), 38.2km against ~35 planned, back squat 100kg × 5 at RPE 7, 15km longest run with 4×5min. Issues: ~4km over plan, Session A 89 min, pull-ups short again, no Achilles mornings logged. Next: hold ~35km.

## [2026-11-22] model | Achilles defaults to 0; weekly running same or higher
- Jack: the Achilles is 0 unless he says otherwise `[stated, 2026-11-22]`. `achilles_next_am` is now logged as 0 by default and changed only when he reports a number. Build week 1 pending fields filled with 0. Rule in `CLAUDE.md` and `review-training`.
- Jack: running can hold around 38km and grow sensibly, in proportion `[stated, 2026-11-22]`. Build block weekly totals updated; the week 1 summary's "over plan" and "Session A 89 min" points corrected in place (the 89 min included cycling).

## [2026-11-22] model | Session A: pull-ups out of last place
- Pull-ups were short three sessions running because they come last and Jack wants to go home `[stated, 2026-11-22]`. Agreed to try `[stated, 2026-11-22]`: pull-ups go into the step-up + press superset (three sets in the rests), two more alongside the knee-drive hold and side plank, which now go last. Build block and `programme-session` updated.

## [2026-11-22] block | Build wk2 planned (23–29 Nov)
- Swansea Mon–Wed (event Wednesday night), London Thursday, Devon Friday night to Monday; gyms only in London `[stated, 2026-11-22]`. Progression run Tuesday, Session B Thursday, Session A Friday, long 14km Saturday and easy 6km Sunday in Devon. Front squat to 70kg (65kg was easy `[stated, 2026-11-22]`). ~39km. Pushed to the Running calendar.

## [2026-11-23] run | Easy 6km, Swansea — Build wk2
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 46
distance_km: 5.80
avg_pace: 7:58
run_type: easy
relative_effort: 14
```
- Planned: Easy 6km, Swansea, evening.
- Done: 5.80km in 46:11 moving, 7:58/km average, 29m gain, 18:21 `[data, Strava 21099381193]`; walked the end while chatting `[stated, 2026-11-23]`. Hamstrings sore, "not painful, nothing to worry about", which Jack puts down to Sunday's RDLs `[stated, 2026-11-23]`.
- Beyond plan: none.
- Capacity: not reported.
- Review: Easy, with walking. Hamstring soreness noted; RDLs to be introduced more gradually.

## [2026-11-23] block | Build: RDLs introduced gradually
- Hamstrings sore (not painful) after the first RDLs at 60kg on 22 Nov; Jack wants them introduced slowly and carefully `[stated, 2026-11-23]`. Week 3: 2×8 @50kg; week 5: 3×8 @50kg; then load by effort. Thursday's Nordic curls drop to 2×3 if the hamstrings are still sore.

## [2026-11-24] run | Progression run 8km, Swansea seafront — Build wk2
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 42
distance_km: 8.03
avg_pace: 5:14
run_type: threshold
relative_effort: 26
hard_km: 2.0
hard_min: 9
```
- Planned: Progression run ~8km on the seafront: easy ~6km, last 2km at threshold effort.
- Done: 4km out with a tailwind, 4km back into a heavy headwind ("fuck me difficult"); the last 2km "very hard", HR felt very high, maybe higher than Strava shows `[stated, 2026-11-24]`. 8.03km in 42:06, 18:56 `[data, Strava 21110775617]`. Per km from the stream: 5:38, 5:26, 5:27, 5:25 (tailwind), 5:19, 5:35 (headwind), then 4:32 and 4:26 for the last 2km, HR averaging ~152 and ~148, max 155 `[data, Strava stream]`.
- Beyond plan: none.
- Capacity: not reported.
- Review: Easy part on target. The last 2km held ~4:30 into a heavy headwind, which Jack rated very hard: above the comfortably-hard threshold effort. The HR stream has long stretches of identical values (e.g. flat at 135, 140 and 152), a sign of the wrist sensor dropping out, so Jack's sense that HR was higher than recorded is plausible and the HR here is unreliable. Next time into a headwind: hold the effort, let the pace drop.

## [2026-11-24] review | Correction: progression run was on target
- Corrects the 24 Nov progression run review. The last 2km at 4:32 and 4:26 sit right on Jack's threshold pace from the 14 Nov test (~4:30 → 4:20), so he ran what was planned `[data, log]`. Jack: the plan said 2km threshold, and he had no reliable way to judge effort with the watch playing up `[stated, 2026-11-24]`. Calling it "too hard" was Claude's error.
- What made it feel very hard was the headwind, not the pace choice. Fix for future quality runs: judge effort without the watch (talk test: a full sentence is threshold, a few words is over), and on an out-and-back, put the hard part with the wind behind or on a sheltered loop.

## [2026-11-26] run | Easy — to gym (Session B)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 20
distance_km: 3.13
avg_pace: 6:15
run_type: easy
relative_effort: 8
```
- Planned: Easy 2.5km to the gym.
- Done: 3.13km in 19:33, 6:15/km, 19:46 `[data, Strava 21137131943]`.
- Review: Easy, as planned.

## [2026-11-26] gym | Session B — Build wk2 (full gym)
```yaml
planned: partial
rpe: 7
achilles_next_am: 0
beyond_plan: none
duration_min: 56
gym: full
session: B
reactive_level: 3
relative_effort: 6
```
- Planned: Pogos 3×10 + low box jumps 3×5 first. Trap bar ramp, then 3×5 @100kg. Single-leg standing calf 3×10 + seated 3×12 @45kg. Bench 3×8. Nordic curl 3×3 (2×3 if hamstrings sore). Barbell row 3×8 + Copenhagen long lever 3×20s/side.
- Done: Ran to the gym. Trap bar 3×5 @100kg, RPE 6–7 `[stated, 2026-11-26]`. Low box jumps "fine" `[stated]`, first time this block. Barbell row + Copenhagen plank as a superset `[stated]`. Bench press and Nordic curls not done: ran out of time `[stated]`. Pogos 3×10, single-leg + seated calf raise @45kg, row 3×8 and Copenhagen 3×20s/side done as planned `[stated, 2026-11-26]`. Warm-up and cool-down: not reported. Strava: 56 min, relative effort 6 `[data, Strava 21137131920]`.
- Beyond plan: none.
- Capacity: trap bar 100kg × 3×5 at RPE 6–7, easier than 15 Nov at the same load. Reactive Level 3 complete for the first time (box jumps added).
- Review: Partial: bench and Nordics dropped for time. Bench ranking below the legs is the agreed order; Nordics are the second Session B running to go (15 Nov too). Trap bar at RPE 6–7 moves to 105kg next even week. Session A tomorrow.
- Corrected 2026-11-26: pogos, calf raises, row and Copenhagen done as planned, not "not reported" (Jack).

## [2026-11-26] run | Easy — home (Session B)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 18
distance_km: 3.00
avg_pace: 5:55
run_type: easy
relative_effort: 5
```
- Planned: Easy 2.5km home.
- Done: 3.00km in 17:49, 5:55/km, 21:02 `[data, Strava 21137131926]`.
- Review: Easy, as planned.

## [2026-11-27] block | Session B slimmed; no weekday-midday gym
- Session B from week 3: Nordic 2×3 and Copenhagen 2×20s/side move into the warm-up (Jack's idea), bench and row become one superset; four working blocks after the warm-up instead of seven. Agreed to try `[stated, 2026-11-27]`.
- Weekday gym only early morning or evening, never midday `[stated, 2026-11-27]`. Filed in `athlete.md`.

## [2026-11-27] gym | Session A — Build wk2 (home gym, short)
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
duration_min: 32
session: A
reactive_level: 3
relative_effort: 4
```
- Planned: 30-minute version at the home gym, after 5.5h sleep and only if feeling OK: front squat ramp, then 3×5 @70kg (ceiling 72.5kg); Bulgarian split squat 3×8/leg @2×18kg + pull-ups 3×3. Overhead press, knee-drive hold and side plank cut for time.
- Done: Front squat and Bulgarian split squat as planned `[stated, 2026-11-27]`, so front squat 3×5 @70kg and BSS 3×8/leg @2×18kg. Romanian deadlift 3×10 @20kg to finish, as a replacement for the cut slots and a sensible, lighter version of the RDL after going too heavy on 22 Nov `[stated, 2026-11-27]`. Pull-ups not mentioned. Strava: 32 min, relative effort 4, 07:34 `[data, Strava 21147639263]`.
- Beyond plan: none. The RDLs replaced cut slots `[stated, 2026-11-27]`.
- Capacity: front squat 70kg × 3×5, heaviest on record (previous 65kg, 14 Oct and 13 Nov).
- Review: The key lift done on short sleep, at the planned load. Light RDLs as the gradual reintroduction Jack wanted after the 22 Nov soreness. Front squat RPE not given, so next even week holds at 70kg unless Jack says it was RPE 7 or easier.
- Corrected 2026-11-27: RDLs were a replacement, not an extra (Jack); beyond_plan RDL → none.

## [2026-11-28] rest | Rest day, long run moved to Sunday — Build wk2
```yaml
planned: no
achilles_next_am: 0
beyond_plan: none
```
- Planned: Long run 14km easy, Devon.
- Done: Rest. Shattered from travel and work; long run moved to Sunday `[stated, 2026-11-28]`.
- Review: The right call after 5.5h sleep, an early session and travel.

## [2026-11-28] block | Build wk2: long run to Sunday
- Long run moves to Sunday in place of the easy 6km `[stated, 2026-11-28]`. 14km planned, ceiling 16km under the spike rule; Jack's 18km would be +3km on the 4-week longest. Missed volume isn't made up.

## [2026-11-29] run | Long run 16km, hilly, Devon — Build wk2
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 91
distance_km: 16.01
avg_pace: 5:42
run_type: long
relative_effort: 79
```
- Planned: Long 14km, slow and easy, moved from Saturday; up to 16km only if genuinely easy, 16km ceiling.
- Done: "HILLY", kept easy throughout, walked when the effort went high `[stated, 2026-11-29]`. 16.01km in 91:19 moving (96:20 elapsed), 5:42/km, 325m gain, Teignbridge, 08:54 `[data, Strava 21163520916]`.
- Beyond plan: none. 16km is the agreed ceiling.
- Capacity: longest run of the year, 16.0km (previous 15.0km, 21 Nov) `[data, log]`, with 325m of climbing.
- Review: Effort-led on hills, walking to keep it easy: exactly how a hilly long run should go. At the ceiling, not over it. Relative effort 79 is the week's biggest load, from the climbing.

## [2026-11-29] review | Week 2 summary
- Build week 2 summary written in `wiki/blocks/2026-11-build.md`: 36.0km in 5 runs, both gym sessions partial for time, Saturday rest, 16km hilly long run kept easy. Bests: front squat 70kg 3×5, trap bar 100kg at RPE 6–7. Next: slimmed Session B, back squat 100kg, 2×10min threshold in the long run.

## [2026-11-30] block | Build wk3 planned (30 Nov – 6 Dec)
- Swansea Monday (amber warning: rest), easy 5km Tuesday morning before travelling, London Wednesday to Sunday `[stated, 2026-11-29, 2026-11-30]`. Session A Wednesday (back squat 100kg 3×5), strides Thursday, long run 15km with 2×10min threshold Saturday, slimmed Session B Sunday. ~36km. Pushed to the Running calendar.

## [2026-12-01] block | Build wk3: Tuesday rest, runs to and from Wednesday's gym
- Very tired from Swansea and Devon travel; Tuesday's easy run moves to Wednesday as 2×2.5km to and from Session A `[stated, 2026-12-01]`. Back squat 100kg only if the warm-up feels normal, else 95kg.

## [2026-12-02] block | Build wk3: Session A to Friday
- Rain Wednesday, Thursday tight for time `[stated, 2026-12-02]`: Wednesday easy 6km, Thursday easy 6km + strides, Session A Friday with runs to and from. Back squat 95kg unless the warm-up feels light, the day before the quality long run.

## [2026-12-01] rest | Rest day, travel — Build wk3
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
```
- Planned: Rest (changed 1 Dec: very tired from travel).
- Done: Rest `[stated, 2026-12-01]`.

## [2026-12-02] run | Easy 6km, rain — Build wk3
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 34
distance_km: 6.01
avg_pace: 5:41
run_type: easy
relative_effort: 15
```
- Planned: Easy 6km (Session A moved to Friday for the rain).
- Done: 6.01km in 34:14 moving (47:06 elapsed), 5:41/km, 37m gain, London, 19:31, rain, 9.6°C `[data, Strava 21206649866]`.
- Beyond plan: none.
- Capacity: not reported.
- Review: Easy, in the band. Easy 6km + strides tomorrow.

## [2026-12-03] run | Easy 6.5km — Build wk3
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 36
distance_km: 6.50
avg_pace: 5:32
run_type: easy
relative_effort: 17
```
- Planned: Easy 6km + strides 4–6×20s.
- Done: 6.50km in 35:59, 5:32/km, 14m gain, London, 18:53 `[data, Strava 21219454297]`. Strides: not reported.
- Beyond plan: none.
- Capacity: not reported.
- Review: Easy, at the quick end of the band. Session A Friday with runs to and from; squats at 95kg unless the warm-up feels light.

## [2026-12-04] run | Easy — to gym (Session A)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 18
distance_km: 3.02
avg_pace: 5:52
run_type: easy
relative_effort: 4
```
- Planned: Easy 2.5km to the gym.
- Done: 3.02km in 17:42, 5:52/km, 20:03 `[data, Strava 21230282922]`.
- Review: Easy, as planned.

## [2026-12-04] gym | Session A — Build wk3 (full gym)
```yaml
planned: partial
rpe: 8
achilles_next_am: 0
beyond_plan: none
duration_min: 48
gym: full
session: A
reactive_level: 3
relative_effort: 8
```
- Planned: Back squat ramp, then 3×5 with set 1 at 100kg (all at 100 if RPE ≤7, sets 2–3 at 95 if RPE 8). High-knee step-up 3×8/leg @2×15kg + overhead press 3×6–8 @32.5kg + pull-ups 3×3 in the rests. Knee-drive hold + side plank with the last 2 pull-up sets.
- Done: Ran to the gym. Back squat ramp and 3×5 @100kg, RPE 7–8, "felt good… really enjoyed it" `[stated, 2026-12-04]`. High-knee step-up + overhead press superset as planned, press @30kg because of the weights available `[stated]`. Then stopped and ran home: late (8.30pm start), didn't fancy more; feeling unwell, all above the neck `[stated, 2026-12-04]`. Pull-ups, knee-drive hold and side plank not done. Strava: 48 min, relative effort 8 `[data, Strava 21230282903]`.
- Beyond plan: none. Press at 30kg is kit.
- Capacity: back squat 100kg × 3×5, heaviest working sets on record (previous 95kg × 3×5, 20 Oct; 100kg × 1 set, 19 Nov).
- Review: The key lift done and progressed, on a late night while getting a cold. Sets at RPE 7–8: under the effort rule the back squat holds at 100kg next odd week. Pull-ups missed again, this time by stopping early rather than by order. Early night; the long run tomorrow with a friend, sensibly.

## [2026-12-04] run | Easy — home (Session A)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 18
distance_km: 3.00
avg_pace: 5:57
run_type: easy
relative_effort: 6
```
- Planned: Easy 2.5km home.
- Done: 3.00km in 17:52, 5:57/km, 21:09 `[data, Strava 21230282980]`.
- Review: Easy, as planned.

## [2026-12-05] run | Long run with 2×10min threshold, with Luka — Build wk3
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: 5km extra looking for snood
duration_min: 111
distance_km: 20.00
avg_pace: 5:32
run_type: long
relative_effort: 66
hard_km: 4.42
hard_min: 20
```
- Planned: Long 15km: 4km easy, 2×10min at threshold effort, 2min jog, easy to 15km. 15km ceiling.
- Done: Watch workout `[data, Jack's screenshot]`: warm-up 4.81km at 5:32; rep 1 10:00, 2.19km at 4:34; 2:00 recovery (0.20km); rep 2 10:00, 2.23km at 4:30; 2:00 recovery (0.18km); then 6.00km at 5:13; workout total 15.60km in 1:21:58. Luka paced the reps `[stated, 2026-12-05]`. Then an extra lap to find a lost snood `[stated]`. Strava for the whole run: 20.00km in 1:50:48 moving (2:02:34 elapsed), 5:32/km, 77m gain, Victoria Park, 8°C `[data, Strava 21234837794]`. Above-the-neck cold the night before `[stated, 2026-12-04]`.
- Beyond plan: ~5km over the 15km ceiling, the snood lap.
- Capacity: longest run of the year, 20.0km (previous 16.0km, 29 Nov) `[data, log]`. Reps even at 4:34 and 4:30, matching the 14 Nov test pace.
- Review: The planned session was spot on: 2×10min evenly paced at threshold, inside 15.6km. The total then went to 20km, +4km on the 4-week longest, which the spike rule caps at 1–2km, and while coming down with a cold. A reason, not a choice, but the load is real: relative effort 66. Sunday's Session B: pogos only, deadlift held at 100kg.

## [2026-12-06] gym | Session B — Build wk3 (home gym, light, cold)
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
duration_min: 45
session: B
reactive_level: 3
relative_effort: 4
```
- Planned: Session B (full gym) with runs to and from; changed on the day to a 15-minute home-gym minimum because of a cold (blocked nose, above the neck) and 20km the day before: deadlift ramp, 2×5 @80kg, single-leg calf raise 2×10/leg.
- Done: Lots of mobility, deadlift ramp, then 3×5 @80kg `[stated, 2026-12-06]`. Walked to the shops after, no runs to and from. Calf raises not mentioned. Strava: 45 min, relative effort 4 `[data, Strava 21254397043]`.
- Beyond plan: none.
- Capacity: not measured.
- Review: Kept the twice-a-week habit with a session sized to a cold, the right trade. Deadlift returns to 100kg next odd week if the cold has cleared.

## [2026-12-06] review | Week 3 summary
- Build week 3 summary in `wiki/blocks/2026-11-build.md`: 38.5km in 5 runs, gym 2/2 both partial. Back squat 100kg 3×5; 2×10min threshold even at 4:34/4:30. Saturday went to 20km (snood), beyond the spike rule, with a cold coming. Next week depends on the cold.

## [2026-12-07] rest | Rest day, cold — Build wk4
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
```
- Planned: Rest (busy Monday night).
- Done: Rest, with a cold `[stated, 2026-12-08]`.

## [2026-12-08] rest | Rest day, cold — Build wk4
```yaml
planned: no
achilles_next_am: 0
beyond_plan: none
```
- Planned: Session A.
- Done: Rest, with a cold `[stated, 2026-12-08]`. Session A moves to Wednesday.

## [2026-12-08] block | Build wk4 planned by feel; 20km with boss next Wednesday
- Rest Monday and Tuesday (cold). Session A Wednesday, easy 6–8km Thursday and 5–7km Friday by feel, long run 16–18km Saturday with an optional tempo inside it if the cold clears, slimmed Session B Sunday with trap bar 105kg `[stated, 2026-12-08]`. ~34–43km.
- Week 5: 20km with Jack's boss on Wednesday 16 Dec in Swansea `[stated, 2026-12-08]`. To plan around the tests.

## [2026-12-09] block | Build wk4: Session A to Friday
- Slow runs Wednesday and Thursday, Session A Friday, long run Saturday, Session B with runs Sunday: two gym sessions kept `[stated, 2026-12-09]`.

## [2026-12-09] run | Easy 6km, slow — Build wk4
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 40
distance_km: 6.07
avg_pace: 6:40
run_type: easy
relative_effort: 13
```
- Planned: Easy run, slow, by feel (getting over a cold; Session A moved to Friday).
- Done: 6.07km in 40:29, 6:40/km, 16m gain, London, 19:20 `[data, Strava 21290594906]`.
- Beyond plan: none.
- Review: Properly slow, as planned while the cold clears.

## [2026-12-10] run | Easy 6km, slow — Build wk4
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 37
distance_km: 6.01
avg_pace: 6:11
run_type: easy
relative_effort: 23
```
- Planned: Easy run, slow, 6–8km by feel.
- Done: 6.01km in 37:11, 6:11/km, 15m gain, London, 19:50, wind 19km/h `[data, Strava 21303316457]`.
- Beyond plan: none.
- Review: Easy, at the bottom of the planned range. Session A tonight, long run tomorrow.

## [2026-12-11] block | Build wk4: Session A and long run together on Saturday
- Friday rest; Saturday run to the gym, Session A, then a slow 16km from the gym `[stated, 2026-12-11]`. Lift first, run slow, no tempo. Sunday's Session B stays; pogos only and trap bar 100kg if legs are heavy.

## [2026-12-11] rest | Rest day — Build wk4
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
```
- Planned: Rest (changed 11 Dec; Session A moved into Saturday).
- Done: Rest `[stated, 2026-12-11]`.

## [2026-12-12] run | Easy — to gym (Session A)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 18
distance_km: 3.09
avg_pace: 5:56
run_type: easy
relative_effort: 7
```
- Planned: Easy 2.5km to the gym, as the warm-up.
- Done: 3.09km in 18:21, 5:56/km, 2°C, 09:05 `[data, Strava 21318748587]`.
- Review: Easy, as planned.

## [2026-12-12] gym | Session A — Build wk4 (full gym)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 60
gym: full
session: A
reactive_level: 3
relative_effort: 11
```
- Planned: Front squat ramp, then 70kg 3×5 (even week, ceiling 70kg). Bulgarian split squat 3×8/leg @2×17.5kg + overhead press 3×6–8 @32.5kg + pull-ups 3×3 in the rests. Knee-drive hold 3×20s/side + side plank 3×30s/side with the last 2 pull-up sets.
- Done: Exactly as planned `[stated, 2026-12-12]`. Strava: 60 min, relative effort 11 `[data, Strava 21318748566]`.
- Beyond plan: none.
- Capacity: first complete Session A of the block, pull-ups included. Overhead press 32.5kg × 3×6–8, up from 30kg.
- Review: Every slot done, in 60 min, with a long run straight after: the reordered Session A did its job. Front squat RPE not given, so 70kg holds next even week unless Jack says it was RPE 7 or easier.

## [2026-12-12] run | Long run 17km after Session A — Build wk4
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: 1km over the 16km
duration_min: 98
distance_km: 17.00
avg_pace: 5:46
run_type: long
relative_effort: 75
```
- Planned: Slow 16km from the gym after Session A, ~6:00/km or slower, no tempo.
- Done: 17.00km in 1:38:03 moving (1:45:39 elapsed), 5:46/km, 83m gain, 3.5°C, 10:24 `[data, Strava 21318749975]`. Strava titles "3/20" and "17/20": 20km of running on the day with the run to the gym `[data, Strava]`.
- Beyond plan: 1km over the 16km, rounding the day to 20km.
- Capacity: 20.1km of running plus a full Session A in one morning.
- Review: Done after lifting, a little quicker than the ~6:00 asked (5:46) and 1km longer, rounding to 20 for the day. Within the spike rule (20km longest, 5 Dec). Session B tomorrow: pogos only and trap bar 100kg if legs are heavy.

## [2026-12-13] run | Easy — to gym (Session B)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 14
distance_km: 2.33
avg_pace: 5:47
run_type: easy
relative_effort: 11
```
- Planned: Easy 2.5km to the gym.
- Done: 2.33km in 13:31, 5:47/km, 16:23 `[data, Strava 21335394211]`.
- Review: Easy, as planned.

## [2026-12-13] gym | Session B — Build wk4 (full gym)
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
duration_min: 70
gym: full
session: B
reactive_level: 3
relative_effort: 10
```
- Planned: New Session B layout: warm-up with Nordic 2×3 + Copenhagen 2×20s/side; pogos 3×10 + low box jumps 3×5; trap bar 105kg 3×5 (100kg if legs heavy); single-leg + seated calf 45kg superset; bench 50kg + row 50kg superset.
- Done: New warm-up "worked" `[stated, 2026-12-13]`. Pogos missed `[stated]`. Everything else as planned, trap bar 3×5 @105kg `[stated]`. Strava: 70 min, relative effort 10 `[data, Strava 21335394207]`.
- Beyond plan: none.
- Capacity: trap bar 105kg × 3×5, heaviest on record (previous 100kg, 26 Nov). Nordics done for the first time since 13 Nov, in the warm-up.
- Review: The new layout did what it was for: Nordics, Copenhagen, bench and row all done, under 75 min, the day after 20km plus Session A. Partial only for the pogos. Trap bar RPE not given, so 105kg holds next even week unless Jack says RPE 7 or easier.

## [2026-12-13] run | Easy — home via an errand (Session B)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: 4.5km extra to pick something up
duration_min: 42
distance_km: 7.00
avg_pace: 6:00
run_type: easy
relative_effort: 15
```
- Planned: Easy 2.5km home.
- Done: 7.00km in 42:00 moving, 6:00/km, 17:49 `[data, Strava 21335394427]`; longer to pick something up `[stated, 2026-12-13]`.
- Review: Easy pace. An errand, not training extra.

## [2026-12-13] review | Week 4 summary
- Build week 4 summary in `wiki/blocks/2026-11-build.md`: 41.5km in 6 runs, the block's biggest; gym 2/2 with the first complete Session A and trap bar 105kg. New Session B layout worked. Next: test week around Wednesday's 20km in Swansea.

## [2026-12-13] block | Build wk5 planned: test week around the 20km
- Swansea Mon–Wed with 20km with Jack's boss on Wednesday, busy Thursday evening, London gym Friday to Sunday `[stated, 2026-12-13]`. Squat triple Friday (Session A), threshold retest Saturday, calf max + deadlift triple Sunday (Session B). ~41km. Heavy-triple protocol added to `tests.md`. Front squat and trap bar were RPE 7 `[stated, 2026-12-13]`: both rise next even week. Pushed to the Running calendar.

## [2026-12-14] run | Easy 6km, rain, Swansea — Build wk5
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 34
distance_km: 6.02
avg_pace: 5:35
run_type: easy
relative_effort: 20
```
- Planned: Easy 6km, Swansea.
- Done: 6.02km in 33:35, 5:35/km, 18m gain, 18:26, rain, wind 20km/h `[data, Strava 21346025705]`. "A bit quick" because it was pouring and windy, but kept HR down `[stated, 2026-12-14]`.
- Beyond plan: none.
- Review: 5:35 is inside the easy band, and HR kept low by Jack's account. Rest tomorrow, 20km with his boss Wednesday.

## [2026-12-16] run | Long run 14km with boss, Swansea — Build wk5
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
duration_min: 77
distance_km: 14.06
avg_pace: 5:29
run_type: long
relative_effort: 45
```
- Planned: 20km easy with Jack's boss, Swansea, conversational.
- Done: 14.06km in 77:00, 5:29/km, 44m gain, 06:25, rain `[data, Strava 21363006091]`. Cut short: rainy and tired; kept a good pace with a good heart rate `[stated, 2026-12-16]`.
- Beyond plan: none.
- Review: 6km short of the plan, by choice, two days before the test weekend. Tired legs before a squat test are the bigger cost, so stopping was sensible. Rest tomorrow; squat triple Friday.

## [2026-12-18] block | Build: tests moved to week 6
- Tests moved to next week `[stated, 2026-12-18]`: back squat triple Monday 21, calf max + deadlift triple Wednesday 23 (no gym on the 24th), threshold retest at home on 26 or 27 Dec. This weekend: Session A with 15km Saturday, Session B Sunday, anchors held at 2×5 @90kg so the tests are fresh. Calendar updated.

## [2026-12-17] rest | Rest day — Build wk5
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
```
- Planned: Rest (busy evening, recovery from Wednesday's run).
- Done: Rest. No Strava activity `[data, Strava]`.

## [2026-12-18] rest | Rest day, tests moved — Build wk5
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
```
- Planned: Session A + back squat triple test; changed on the day to rest, tests moved to week 6 `[stated, 2026-12-18]`.
- Done: Rest; a short run was considered but not done `[stated, 2026-12-19]`.

## [2026-12-19] run | Easy — to gym (Session A)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 17
distance_km: 3.08
avg_pace: 5:40
run_type: easy
relative_effort: 8
```
- Planned: Easy ~3km to the gym, the first part of 15km in total for the day `[stated, 2026-12-19]`.
- Done: 3.08km in 17:27, 5:40/km, rain, 10:26 `[data, Strava 21398252289]`.
- Review: Easy, as planned.

## [2026-12-19] gym | Session A — Build wk5, light before tests (full gym)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 54
gym: full
session: A
reactive_level: 3
relative_effort: 11
```
- Planned: Back squat 2×5 @90kg only (squat test Monday). High-knee step-up 3×8/leg @2×15kg + overhead press 3×6–8 @32.5kg + pull-ups 3×3 in the rests. Knee-drive hold 3×20s/side + side plank 3×30s/side.
- Done: "All done" `[stated, 2026-12-19]`. High-knee step-up 3×8/leg @2×15kg, "great" `[stated, 2026-12-19]`. Overhead press 3×6 @32.5kg `[stated]`. Strava: 54 min, relative effort 11 `[data, Strava 21398252263]`.
- Beyond plan: none.
- Capacity: step-ups up to 2×15kg, felt great. Overhead press 32.5kg × 3×6, bottom of the 6–8 range.
- Review: Light anchor taken as agreed, after Jack first wanted 100kg and chose 90 once the reason was clear `[stated, 2026-12-19]`. Squat test Monday. Press holds at 32.5kg until 3×8; step-ups to 2×17.5kg next odd week if every set stays RPE 7 or easier.
- Corrected 2026-12-19: step-ups "great" and press 3×6 added (Jack).

## [2026-12-19] run | Easy 12km after Session A — Build wk5
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 67
distance_km: 12.01
avg_pace: 5:36
run_type: long
relative_effort: 33
```
- Planned: 12km easy from the gym, 15km in total for the day `[stated, 2026-12-19]`.
- Done: 12.01km in 1:07:20 moving, 5:36/km, 61m gain, rain, wind 16km/h, 11:38 `[data, Strava 21398252720]`.
- Beyond plan: none.
- Review: 15.1km for the day after the gym, inside the easy band. Session B tomorrow with the deadlift held at 2×5 @90kg.

## [2026-12-15] rest | Rest day — Build wk5
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
```
- Planned: Rest, before the Wednesday run.
- Done: Rest. No Strava activity `[data, Strava]`.

## [2026-12-20] run | Easy — to gym (Session B)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 18
distance_km: 3.05
avg_pace: 5:45
run_type: easy
relative_effort: 11
```
- Planned: Easy 2.5km to the gym.
- Done: 3.05km in 17:33, 5:45/km, 16:50 `[data, Strava 21413296822]`.
- Review: Easy, as planned.

## [2026-12-20] gym | Session B — Build wk5, light before tests (full gym)
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: none
duration_min: 51
gym: full
session: B
reactive_level: 3
relative_effort: 7
```
- Planned: Warm-up with Nordic 2×3 + Copenhagen 2×20s/side; pogos 3×10 + low box jumps 3×5; conventional deadlift 2×5 @90kg only (test Wednesday); calf superset 2 sets; bench 3×8 + row 3×8; RDL 2×8 @50kg.
- Done: Warm-up, jumps, deadlift and calf work done `[stated, 2026-12-20]`, no detail given. Bench, row and RDL not done: no time `[stated]`. Strava: 51 min, relative effort 7 `[data, Strava 21413296785]`.
- Beyond plan: none.
- Review: Everything that feeds the tests done; the upper-body superset and the RDL dropped. RDL hasn't been done since 22 Nov, so its gradual restart is still to start. Squat triple test tomorrow.

## [2026-12-20] run | Easy — home (Session B)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 17
distance_km: 3.08
avg_pace: 5:39
run_type: easy
relative_effort: 6
```
- Planned: Easy 2.5km home.
- Done: 3.08km in 17:23, 5:39/km, 17:59 `[data, Strava 21413296648]`.
- Review: Easy, as planned.

## [2026-12-20] review | Week 5 summary
- Build week 5 summary in `wiki/blocks/2026-11-build.md`: 41.3km in 6 runs, gym 2/2 (B partial), tests moved to week 6, no quality run. Next: squat test Monday, calf + deadlift Wednesday, threshold retest 26/27 Dec.

## [2026-12-22] model | Session A: knee-drive hold and side plank into the warm-up
- Jack: the side plank and knee-drive hold are bodyweight, easy, and boring at the end of a session, so they go in the warm-up `[stated, 2026-12-22]`. 2 sets each in the warm-up; Session A now ends with the pull-ups. Block and `programme-session` updated, zip rebuilt.

## [2026-12-21] run | Easy — to gym (Session A, squat test)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 19
distance_km: 3.03
avg_pace: 6:23
run_type: easy
relative_effort: 10
```
- Planned: Easy run to the gym.
- Done: 3.03km in 19:23, 6:23/km, rain, 17:56 `[data, Strava 21434554813]`.
- Review: Easy, as planned.

## [2026-12-21] gym | Session A + back squat triple test — Build wk6 (full gym)
```yaml
planned: yes
rpe: 9
achilles_next_am: 0
beyond_plan: none
duration_min: 53
gym: full
session: A
reactive_level: 3
relative_effort: 12
```
- Planned: Back squat heavy triple test (ramp, then triples in 5kg jumps from 100kg; stop at RPE 9 or when bar speed drops), then step-up 3×8/leg @2×15kg + overhead press 32.5kg + pull-ups; knee-drive hold + side plank.
- Done: Back squat **3 reps @115kg, RPE 9** `[stated, 2026-12-21; 2026-12-22]`. Rest of Session A done `[stated]`. Strava: 53 min, relative effort 12 `[data, Strava 21434554797]`.
- Beyond plan: none.
- Capacity: back squat 115kg × 3 at RPE 9, estimated 1RM ~126kg (Epley, ×1.1). Heaviest squat on record; previous best working sets 100kg × 3×5 at RPE 7–8 (4 Dec).
- Review: Clean test: stopped at RPE 9, on fresh legs after a light weekend. Next block's back squat working sets can be set from ~126kg.

## [2026-12-21] test | Back squat heavy triple — Build wk6
- Conditions: Monday evening, ran 3km to the gym in the rain, two days after a light Session A (2×5 @90kg) and a 12km run; one day after a light Session B.
- Result: **115kg × 3 at RPE 9** `[stated, 2026-12-22]` → estimated 1RM **~126kg** (Epley) `[data, calculation]`.
- First squat e1RM on record; no previous column to compare.

## [2026-12-21] run | Easy — home (Session A)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 17
distance_km: 3.02
avg_pace: 5:44
run_type: easy
relative_effort: 11
```
- Planned: Easy run home.
- Done: 3.02km in 17:20, 5:44/km, rain, 19:13 `[data, Strava 21434554815]`.
- Review: Easy, as planned.

## [2026-12-22] block | Build extended to 8 weeks (to 10 Jan)
- Jack: too many tests in one week, the run test might not happen over Christmas, and 8 weeks is fine if it spreads things out `[stated, 2026-12-20; 2026-12-22]`. Gym tests stay in week 6 (squat 21 Dec done, calf + deadlift 23 Dec); threshold retest moves to Saturday 9 Jan at Victoria Park. Week 7 is a holiday week; block review ~10 Jan.

## [2026-12-22] run | Easy 6km — Build wk6
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 35
distance_km: 6.19
avg_pace: 5:39
run_type: easy
relative_effort: 11
```
- Planned: Easy 5–6km, between the squat test and the deadlift test.
- Done: 6.19km in 34:57, 5:39/km, London, 18:25 `[data, Strava 21435349796]`.
- Beyond plan: none.
- Review: Easy, as planned. Calf max + deadlift triple tonight.

## [2026-12-23] gym | Session B + calf max and deadlift triple tests — Build wk6 (full gym)
```yaml
planned: partial
achilles_next_am: 0
beyond_plan: 130kg deadlift single after the triple
duration_min: 72
gym: full
session: B
reactive_level: 3
relative_effort: 9
```
- Planned: Warm-up with Copenhagen 2×20s/side (Nordics dropped for test day `[stated, 2026-12-23]`). Seated calf raise max (ramp, then +5kg singles). Conventional deadlift heavy triple (ramp, triples from 105kg in 5kg jumps, stop at RPE 9). Bench 3×8 + row 3×8 if time.
- Done: Seated calf raise max **100kg**, the next felt rushed `[stated, 2026-12-23]`. Bodyweight 77.3kg `[stated]`. Conventional deadlift **125kg × 3** at **RPE ~8** `[stated, 2026-12-24]`, then **130kg × 1** `[stated]`. Bench and row not done: the tests took too long `[stated]`. Ran to and from the gym. Strava: 72 min, relative effort 9 `[data, Strava 21447226047]`.
- Beyond plan: a 130kg single after the 125kg triple; the protocol stops at the triple.
- Capacity: seated calf raise 100kg = **1.29× bodyweight** (was 90kg = 1.14× at 79kg, 15 Nov). Deadlift 125kg × 3 → estimated 1RM ~138kg (Epley); 130kg single, heaviest deadlift on record. Previous best working sets 100kg × 3×5 (conventional) and 105kg × 3×5 (trap bar).
- Review: Both tests well up: calf +10kg and a lighter body; deadlift triple 25kg over the working load. The 130 single went past the protocol, harmless on a test day. The triple at RPE ~8 means the ~138kg estimate is, if anything, conservative. Bench and row dropped, as agreed if short of time.
- Corrected 2026-12-24: triple RPE ~8 added (Jack).

## [2026-12-23] test | Seated calf raise max and deadlift heavy triple — Build wk6
- Conditions: Wednesday evening, two days after the squat test, one day after an easy 6km. Copenhagen in the warm-up, no Nordics, no jumps.
- Seated calf raise: **100kg single** at **77.3kg** bodyweight = **1.29×** `[stated, 2026-12-23]` (baseline 90kg = 1.14× at 79kg, 15 Nov). Stopped when the next rep felt rushed, the same stop rule as before.
- Conventional deadlift: **125kg × 3 at RPE ~8** → estimated 1RM **~138kg** (Epley) `[stated, data]`; then 130kg × 1 `[stated]`.

## [2026-12-23] run | Easy — to gym (tests)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 17
distance_km: 3.01
avg_pace: 5:38
run_type: easy
relative_effort: 4
```
- Planned: Easy run to the gym.
- Done: 3.01km in 16:56, 5:38/km, 17:40 `[data, Strava 21447226080]`.
- Review: Easy, as planned.

## [2026-12-23] run | Easy — home (tests)
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 16
distance_km: 3.01
avg_pace: 5:28
run_type: easy
relative_effort: 4
```
- Planned: Easy run home.
- Done: 3.01km in 16:26, 5:28/km, 19:09 `[data, Strava 21447226222]`.
- Review: Easy, at the quick edge of the band.

## [2026-12-25] run | Easy 6km, Christmas Day — Build wk6
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 32
distance_km: 6.01
avg_pace: 5:16
run_type: easy
relative_effort: 17
```
- Planned: Rest or an easy run, as Jack likes (home).
- Done: 6.01km in 31:39, 5:16/km, 10:25, no route or elevation recorded `[data, Strava 21463933648]`. Very low heart rate; run to effort, not pace `[stated, 2026-12-26]`. Stream: km splits ~5:00–5:30, HR mostly 132–149, 155 only in the last 200m `[data, Strava stream]`.
- Review: Easy by effort. The pace band is a guide; effort and HR lead.
- Corrected 2026-12-26: easy by effort with a very low HR, not quicker than easy (Jack).

## [2026-12-26] run | Long run 20km, windy, Suffolk — Build wk6
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
duration_min: 112
distance_km: 20.14
avg_pace: 5:35
run_type: long
relative_effort: 64
```
- Planned: Boxing Day 20km with parkrun in the middle, Jack's own plan `[stated, 2026-12-26]` (the block suggested easy runs as he likes, 5–10km).
- Done: 20.14km in 1:52:28 moving (2:25:47 elapsed), 5:35/km, 180m gain, East Suffolk, 08:05, wind 26km/h `[data, Strava 21471442313]`.
- Beyond plan: none.
- Splits: km 1–6 5:12–5:30; ~13 min wait before parkrun; parkrun (km 8–13) 5:27, 5:31, 6:01, 5:22, 5:52, 5:38, easy effort; km 14–18 5:34–6:29; km 19–20 5:14, 5:03. HR mostly 132–149 `[data, Strava stream]`. No hard block.
- Capacity: equals the longest run of the block (20.0km, 5 Dec).
- Review: A planned Boxing Day long run, parkrun included, inside the spike rule (equal to the 4-week longest). Two days after the deadlift test.
- Corrected 2026-12-26: planned by Jack with parkrun in the middle, not over plan (Jack); planned partial → yes, beyond_plan → none.

## [2026-12-26] model | Splits checked on every run
- Jack: check the Strava data for every run, before asking or flagging; don't ask what the data already shows `[stated, 2026-12-26]`. `review-training` now requires the stream (pace splits and HR) for every run, in the Done line. Applied to the 25 and 26 Dec runs.

## [2026-12-27] block | Build wk7 planned
- Easy run up to 10km Monday `[stated, 2026-12-27]`, rest Tuesday, Session A Wednesday with loads from the tests (back squat 102.5kg), tempo Thursday morning, rest New Year's Day, long run 16–18km Saturday, Session B Sunday (deadlift 107.5kg, seated calf 55kg). ~38–46km. Pushed to the Running calendar.

## [2026-12-28] run | Easy 12km, Suffolk — Build wk7
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: 2km extra to get home
duration_min: 74
distance_km: 12.01
avg_pace: 6:11
run_type: easy
relative_effort: 29
```
- Planned: Easy run, up to 10km `[stated, 2026-12-27]`.
- Done: 12.01km in 1:14:19 moving (1:33:11 elapsed, two stops), 6:11/km, 82m gain, East Suffolk, 14:42, wind 26km/h `[data, Strava 21499426285]`. A bit longer to get home `[stated, 2026-12-28]`. Stream: first 3km ~5:30/km, HR 133–143; km 4–9 ~6:10–6:40/km, HR mostly 110–130; last ~3km ~5:15/km, HR 140–150 `[data, Strava stream]`.
- Beyond plan: 2km over the 10km, to get home.
- Review: Easy throughout by HR, very easy in the middle. Rest tomorrow; Session A Wednesday.

## [2026-12-29] rest | Rest day — Build wk7
```yaml
planned: yes
achilles_next_am: 0
beyond_plan: none
```
- Planned: Rest (no run on the 29th `[stated, 2026-12-27]`).
- Done: Rest. No Strava activity `[data, Strava]`.

## [2026-12-30] rest | Rest day, unwell — Build wk7
```yaml
planned: no
achilles_next_am: 0
beyond_plan: none
```
- Planned: Session A (back squat 102.5kg 3×5).
- Done: Rest, feeling unwell `[stated, 2026-12-30]`.
- Review: Right call. Session A to be placed once he's well; the block's illness trigger keeps running easy until then.

## [2026-12-30] block | Build wk7 adjusted for illness
- Unwell; week adjusted at Jack's request `[stated, 2026-12-30]`. Thursday easy up to 6km or rest (no tempo), Friday rest, Saturday run to the gym + Session A + ~12km easy, Sunday Session B as planned. All only if well. Calendar updated.
