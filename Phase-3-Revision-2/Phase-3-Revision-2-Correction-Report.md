# Pigeon Game — Phase 3 Planning Package, Revision 2 Correction Report

**Document:** `Pigeon_Game_Phase_3_Revision_2_Correction_Report.md`
**Date:** 25 December 2026
**Revision:** v1.2 (Revision 2), superseding v1.1 (Revision 1, delivered 25 Dec 2026 17:40)
**Status:** **REVISION — AWAITING USER REVIEW.** Nothing in this revision is approved. Nothing has been applied to the Master Plan, the Progress Ledger, the GDD, the architecture, or any other project file. No installation, download, repository creation, code, or push to main has happened.

## What happened

The v1.1 Phase 3 planning package (Revision 1, delivered 25 Dec 2026 17:40 and published for independent review on GitHub branch `phase-3/revision-1-review`, commit `e5f33993`) was reviewed. The overall structure was found acceptable, but the package was **not approved**. Five corrections were required. All five are addressed in this revision. No additional inconsistency was found in the same pass.

## Headline changes the reviewer must notice

Two of the five corrections change what a reader takes away from the package:

1. **First to 300 is now a score, not a count.** v1.1 said "first to 300 therefore means exactly three correct eliminations" in three places. That is false when a wrong elimination has cost −50: three correct with one wrong is 250, and the match runs on. v1.2 states the formula everywhere it matters — score = 100 × correct − 50 × wrong, match ends as soon as a score reaches 300 — with the worked cases (3 correct + 0 wrong = 300, ends; 3 correct + 1 wrong = 250, continues; 4 correct + 1 wrong = 350, ends).
2. **Stage 3.1's entry condition now names the implementation approval explicitly.** v1.1's §12 said Stage 3.1 begins only after the separate implementation approval, but Stage 3.1's own entry condition did not require it — so on the package's own stage rules, setup work (installs, repo creation) could have started on package approval alone. v1.2 closes that gap in the one place it lived, and the identical sequence now appears in the header, §10.4, §12, and the roadmap proposal §§1 and 5.

The other three corrections (identification audio, AC-15 randomisation, map verification) change no count and no stage: still fifteen acceptance criteria (AC-1–AC-15), still seven stages, still ~17–30 focused days.

## The 5 required corrections

### 1. Approval contradiction (§12 vs Stage 3.1 Entry) — resolved

**What was wrong in v1.1:** §12 step 4 said "Stage 3.1 begins only after it [the implementation approval]", and §10.4 item 5 said the same — but §6's rule is "a stage begins only when its entry condition holds", and Stage 3.1's entry condition read only "This package approved; AD-01 (Godot pin) and AD-02 (bundle ID) confirmed by the user at kickoff." The entry condition therefore held immediately after kickoff, before the separate implementation approval — so the package contradicted itself on when the first installation, download, and repository creation may happen.

**What changed in v1.2:**
- Stage 3.1 Entry now reads: "Planning-package approval granted; kickoff confirmations complete (§10.4: AD-01, AD-02, baselines, placeholder-shot choice, working method); **and the separate Phase 3 implementation approval granted after kickoff (§12).** Stage 3.1 is the first implementation work — it does not begin on package approval alone, and its entry condition names the implementation approval explicitly so it cannot be read as permitting setup work before it."
- §12 step 2 now adds: "Kickoff performs no installation, download, repository creation, coding, or push — it is a confirmation session only, and it does not authorise building."
- §12 step 4 now adds: "Stage 3.1 begins only after it — its entry condition (§6, Stage 3.1) names the implementation approval explicitly."
- The header status line now ends: "Stage 3.1 begins only after it (§6, Stage 3.1 Entry)."
- The roadmap proposal matches: §1 item 3 and §5 step 4 now carry the same Stage 3.1 sentence.

**Verification:** `grep "separate Phase 3 implementation approval granted"` returns the Stage 3.1 Entry row; the four-step sequence in the header, §10.4, §12, and the proposal §§1/5 now agrees word for word on the order (package approval → kickoff confirmations → separate implementation approval → Stage 3.1).

### 2. Scoring logic (first to 300) — corrected

**What was wrong in v1.1:** three places equated "first to 300" with "exactly three correct eliminations": the §3.2 Scoring row ("first to 300 therefore means exactly three correct eliminations"), AC-9 (criterion and verification: "third correct elimination ends the match immediately"), and Stage 3.6 work ("first to 300 — exactly three correct eliminations with no streak"). With the −50 penalty for a wrong elimination, three correct eliminations reach 300 only when there are zero wrong eliminations; three correct with one wrong is 250 and the match must continue.

**What changed in v1.2:**
- §3.2 Scoring row now states the formula and the worked cases: score = 100 × correct − 50 × wrong; the match ends as soon as a score reaches 300. Three correct reach 300 only with zero wrong (3 × 100 − 0 = 300); one wrong means a fourth correct is needed (4 × 100 − 50 = 350); two wrongs also need a fourth (4 × 100 − 100 = 300); three wrongs need a fifth (5 × 100 − 150 = 350). The minimum to win is three correct eliminations — with no wrongs.
- AC-9 now states the win as the score formula (with a pointer to §3.2 Scoring), and its verification now requires two scripted accelerated-clock cases: three correct with zero wrong ends the match at 300, and three correct with one wrong leaves the score at 250 and the match running until a fourth correct reaches 350.
- Stage 3.6 work now states the same formula and pointer.
- §11.1 unit tests now assert the win threshold explicitly: three correct with zero wrong = 300 and the match ends; three correct with one wrong = 250 and the match continues; four correct with one wrong = 350 and the match ends.

**Verification:** `grep "exactly three correct"` and `grep "third correct elimination"` over v1.2 return zero hits. The arithmetic was checked by hand: 3×100−0=300; 3×100−50=250; 4×100−50=350; 4×100−100=300; 5×100−150=350. No other scoring statement changed: per-shot scoring (+100 / −50 / 0, no floor, no streak) is untouched, and AC-7's per-shot checks are unchanged.

### 3. Identification contradiction (NPC cooing vs audio distinction) — resolved

**What was wrong in v1.1:** §3.4 said a cooing bird is an NPC (tell I-6: "Humans never coo; only NPCs coo"), which is an audible distinction — while the "What identification is NOT" paragraph said "no label, outline, icon, colour, **sound**, or UI element distinguishes a human pigeon from an NPC placeholder." Both cannot be true: either cooing distinguishes an NPC, or no sound distinguishes anything.

**What changed in v1.2:** the distinction is now drawn in the same words in all three places it appears:
- §3.4 intro: identification is by "observed behaviour alone — what a pigeon does, including the sounds its behaviour produces (an NPC coo is tell I-6, not an added cue)."
- I-6 now adds: "The coo is the NPC's own behaviour, not a marker added for the player; it is the only sound that distinguishes an NPC from a human."
- The "What identification is NOT" paragraph now reads: "no label, outline, icon, colour, **added sound cue**, or UI element distinguishes a human pigeon from an NPC placeholder. The one audible difference is NPC behaviour itself, not an aid added for the player: NPC placeholders coo (tell I-6) — a cooing bird is an NPC — while the human pigeon never coos; but silence proves nothing, since most NPCs are silent most of the time. No other sound distinguishes humans from NPCs: there are no footstep, wingbeat, or voice differences, and no sound radar or audio marker exists in the prototype."

**Verification:** `grep -i sound` over the identification sections (§3.3 line 174, §3.4, AC-10, AC-15) now returns only mutually consistent statements: the coo is the single audible difference and it is NPC behaviour, not an added cue; every other sound claim is an absence (no added cue, no radar, no marker). The rule itself is unchanged — humans never coo, only NPCs coo, silence proves nothing — and no tell was added, removed, or reworded beyond this clarification.

### 4. AC-15 strengthened (randomised fixture behaviour) — done

**What was wrong in v1.1:** AC-15 used a fixed recorded input script for the second-human test fixture, so a tester who had seen the fixture once could pass later rounds by memorising its route and timing rather than by reading behaviour — the test would measure memory, not identification.

**What changed in v1.2:**
- AC-15 verification: each of the three rounds now uses a **freshly randomised fixture profile**. Before each round the test harness draws, from a seeded random number generator with a different seed per round (seeds recorded in the test log, never reused across the three rounds): the fixture's spawn point, its waypoint sequence, the timing of each tell it shows, which tells it shows (at least two strong tells — I-1, I-2, I-4 — drawn at random), and the NPC count (8–12). The tester must also state which tell(s) they used, and the test log must confirm each named tell actually occurred for that bird in that round — a correct name with no logged tell does not count.
- AC-15 pass: "Correct identification, with at least one logged tell named, in at least 2 of 3 rounds", plus the explicit note that passing by memorising one round's fixture behaviour does not carry to the next round.
- §11.1 fixture (a): the randomisation is defined at the fixture level — AC-15 randomises per round as above; AC-7 keeps a fixed script (scoring, not identification, is under test there).
- Stage 3.7 work: the AC-15 description now carries the randomisation ("each round with a freshly randomised fixture profile — new seed, new route, new tell timing — so memorisation cannot pass the test").
- §11.1 integration-test row: the fixture is now described as "AC-7 fixed script; AC-15 randomised profile per round".

**Verification:** `grep -i randomis` over v1.2 returns the AC-15 verification, the Stage 3.7 work, the §11.1 fixture definition, and the integration-test row — all stating the same mechanism (seeded RNG, different seed per round, seeds logged, never reused). The pass bar is unchanged (at least 2 of 3 rounds); the observation window (up to 60 s) and the NPC count range (8–12) are unchanged.

### 5. Map verification improved (sampling limitation + four route coordinates) — done

**What was wrong in v1.1:** AC-2 defined a 5 m grid (165 sample points) and "four defined routes (street centreline, Roof A, Roof B, Roof C)" — but it never stated what the grid cannot see, and the four routes had no coordinates, no heights, and no measurement method beyond "1 m intervals". A reviewer could not check whether the routes exist on the map or reproduce the measurement.

**What changed in v1.2:**
- AC-2 verification, sightlines: a **second sweep** is added — the same 5 m grid offset by 2.5 m in x and y (14 × 10 = 140 sample points; 305 points total) — so a sightline corridor narrower than 5 m that falls between the first grid's points is caught by the second.
- AC-2 verification now states the **known limitation of the sampling, explicitly**: the grid samples only at 1.5 m eye height above the local surface and only rays to spawn/perch points — a sightline visible from a perch, from flight height, or to a mid-roof position is not sampled, and a corridor narrower than 2.5 m could still fall between points of both sweeps. The residual risk is bounded by the offset sweep, by the cover-spacing sampling, and by the Stage 3.7 playtest (a tester who finds a dominating sightline logs it as a bug under AC-14).
- AC-2 verification, cover spacing: the four routes are now **fixed polylines in map coordinates** (origin at the south-west corner of the 70 m × 50 m footprint, x east 0–70 m, y north 0–50 m; heights in metres above street level): R1 street centreline (0, 25) → (70, 25) at ground level; R2 Roof A centreline (4, 14) → (24, 14) at 6 m; R3 Roof B centreline (27, 14) → (47, 14) at 9 m; R4 Roof C centreline (50, 14) → (66, 14) at 12 m. The measurement method is specified: at each 1 m sample along a route's centreline, at the route's height, the script measures the distance to the nearest hard-cover element at least 0.5 m above the walking surface, recording the maximum gap per route.
- The roof footprints that contain the routes are now part of the test baseline (PROPOSED): Roof A x 4–24 m, y 6–22 m; Roof B x 27–47 m, y 6–22 m; Roof C x 50–66 m, y 6–22 m — the 3 m gaps between roofs are the plank bridge A–B (x 24–27) and the pipe crossing B–C (x 47–50), within the specified 2–3 m gaps.
- AC-2 pass: "both sweeps, 305 points" and "all four routes present at their stated coordinates (±0.5 m)" added.
- Stage 3.2 work: the map is built to the AC-2 route coordinates and footprints; the measurement script is described as "5 m grid sweep + 2.5 m offset second sweep + cover-spacing sampling along the four fixed routes R1–R4".
- §11.1: the integration-test row and fixture (e) now name the offset sweep (305 points total) and routes R1–R4.

**Verification:** the offset grid counts were checked: x = 2.5, 7.5, …, 67.5 is 14 points; y = 2.5, 7.5, …, 47.5 is 10 points; 14 × 10 = 140; 165 + 140 = 305. Every route coordinate lies inside the 70 m × 50 m footprint; every roof route lies inside its roof's footprint; both inter-roof gaps are exactly 3 m, within the specified 2–3 m bridge gaps. The sightline rule itself (no unobstructed ray over 30.0 m) and the cover rule (maximum gap ≤ 10.0 m) are unchanged; the top-down screenshot remains illustration only, not evidence.

## Exact changed sections

**Planning package (`Phase-3-Greybox-Prototype-Planning-Package.md`, 571 lines, unchanged count):** header version + status (§6 Stage 3.1 pointer); §3.2 Scoring row; §3.4 intro, I-6 row, "What identification is NOT" paragraph; AC-2 (verification + pass); AC-9 (criterion + verification); AC-15 (verification + pass); Stage 3.1 Entry; Stage 3.2 Work; Stage 3.6 Work; Stage 3.7 Work; §11.1 (unit-test row, integration-test row, fixture definitions (a) and (e)); §12 (intro line, Phase 3 bullet, steps 2 and 4); Appendix B (this report listed as a source).

**Roadmap proposal (`Phase-3-Roadmap-Proposal.md`, 69 lines, unchanged count):** header version + companion; §1 items 2 and 3; §2 Phase 3 row; §5 step 4 (four-step sequence + Stage 3.1 sentence).

**Unchanged in both files:** every value, filename, requirement, and reference not listed above — including all 18 prototype rows' values, all fifteen acceptance criteria count, all stage efforts (~17–30 focused days), all risks PR-1–PR-10, all dependencies D-1–D-6, the complete NOT list (§9), the phase-status table, and the five baselines and 27 open decisions (all still PROPOSED).

## Files and hashes

| File | Version | Lines | SHA-256 |
|---|---|---|---|
| `Phase-3-Greybox-Prototype-Planning-Package.md` (v1.1, Revision 1) | v1.1 | 571 | `e410e5d83e4a5759751fbddbe3c022cd1fab94a233951098293df8895075fc51` |
| `Phase-3-Greybox-Prototype-Planning-Package.md` (v1.2, this revision) | v1.2 | 571 | `71df397d4145f7cb9e5d9c2b97ffdba3839a43b9f8a892a72c7d2864580e7507` |
| `Phase-3-Roadmap-Proposal.md` (v1.1, Revision 1) | v1.1 | 69 | `696c08c81f80fce0caf3b547e1d2aeb974acc96770dbe06b9a2f873f2e41debc` |
| `Phase-3-Roadmap-Proposal.md` (v1.2, this revision) | v1.2 | 69 | `48a2473c09b135c595729b702fb777d30fc4f820ffb7d285129e38a8de6d8fa6` |
| `Pigeon_Game_Phase_3_Revision_2_Complete.zip` (v1.2 package + proposal + 2 diffs) | v1.2 | — | `d8f1e38c123c19f184612161702fd9c37e0334ffa8fc8a57d3d6a971add71437` |

Diffs (in `workspace/pigeon-game/rev3.2/`): `phase3-rev3.2.diff` (package, 156 diff lines) and `phase3-rev3.2-proposal.diff` (proposal, 44 diff lines). Both diffs were read back in full; every change in them is one of the edits listed above — no unintended change was found.

## What was NOT changed

- The Master Plan, the Progress Ledger, the GDD, the MVP Scope, the Open Decisions document, and all Phase 0–2 files are untouched. Their SHA-256 hashes were re-verified and match the values recorded at delivery (GDD `552a0f4a…`, Open Decisions `b8e2ddcd…`, MVP Scope `f1c538ba…`, Ledger `140c6100…`, architecture original `0297d893…`, ADR original `3c5e0ba9…`, Risks original `7f9a7c30…`). The v1.1 files in `workspace/pigeon-game/rev3.1/` are untouched.
- All 27 open decisions (OD-01–OD-27) and all five gameplay baselines (OD-02, OD-04, OD-05, OD-06, OD-08) remain **PROPOSED — AWAITING USER APPROVAL**. The new roof footprints (AC-2) are labelled as part of the test baseline (PROPOSED); they approve nothing and add no mechanic — they fix the measurement routes the review asked for. No PROPOSED label was removed and no gameplay item was newly marked APPROVED.
- No GDD approved decision was changed, silently or otherwise. The approved decisions (Master Plan §3: humans control pigeons, NPCs coexist, identify/eliminate humans, scoring, cameras, greybox-first, phase order) are untouched.
- No installation, download, repository creation, code, or push to main happened in this revision. The v1.2 files live in `workspace/pigeon-game/rev3.2/` as working copies; publication to a separate GitHub review branch (`phase-3/revision-2-review`) is a separate step after this report, with main unchanged and no merge.

## Verification performed for this revision

1. All 31 edits applied by script with exact-match assertions (each old string required to occur exactly once; the script aborts on any mismatch). All 31 passed.
2. `grep "exactly three correct"` and `grep "third correct elimination"` over v1.2: zero hits.
3. `grep -i sound` over the identification sections (§3.3, §3.4, AC-10, AC-15): only mutually consistent statements — the coo is the single audible difference and it is NPC behaviour, not an added cue.
4. Stage 3.1 Entry names the implementation approval explicitly; the header, §10.4 item 5, §12 steps 2 and 4, and the proposal §§1 and 5 state the same four-step sequence.
5. Scoring arithmetic checked by hand: 3×100−0=300; 3×100−50=250; 4×100−50=350; 4×100−100=300; 5×100−150=350. The unit-test cases (250 continues, 300 ends, 350 ends) are consistent with the formula.
6. Map arithmetic checked: offset grid 14 × 10 = 140 points, 165 + 140 = 305 total. All four route coordinates lie inside the 70 m × 50 m footprint; each roof route lies inside its roof's footprint; both inter-roof gaps are exactly 3 m, within the specified 2–3 m bridge gaps.
7. Both diffs read back in full; every hunk maps to one of the 31 edits listed above.
8. All v1.1 and Phase 0–2 file hashes re-verified unchanged; v1.2 hashes computed fresh.
9. No file was modified outside the two v1.2 working copies. No installation, download, game repository, code, or merge happened.

## Status after this revision

Phase 0 Completed, Phase 1 Completed, Phase 2 Completed. Phase 3 planning package v1.2 (Revision 2) prepared for review — **not approved**. Phase 3 implementation Not Started. Phases 4–11 Not Started. The next step is the user's (and the independent reviewer's) decision on v1.2. If v1.2 is approved, only the planning/documentation updates and kickoff are permitted; implementation still needs a separate explicit approval after kickoff, and Stage 3.1 begins only after that approval.

*End of correction report.*
