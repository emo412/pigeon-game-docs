# Pigeon Game — Phase 3 Planning Package, Revision 1 Correction Report

**Document:** `Pigeon_Game_Phase_3_Revision_1_Correction_Report.md`
**Date:** 25 December 2026
**Revision:** v1.1 (Revision 1), superseding v1.0 (delivered 25 Dec 2026 17:10)
**Status:** **REVISION — AWAITING USER REVIEW.** Nothing in this revision is approved. Nothing has been applied to the Master Plan, the Progress Ledger, the GDD, the architecture, or any other project file. No installation, download, repository creation, code, or push has happened.

## What happened

The v1.0 Phase 3 planning package (7 parts, delivered in chat 25 Dec 2026) was reviewed. The overall structure was found acceptable, but the package was **not approved**. Twelve corrections were required. All twelve are addressed in this revision. One additional inconsistency of the same family (the scope-glint feel claim, P3-17) was found during the same pass and fixed; it is listed as correction 13 below so the reviewer can see it was not in the original twelve.

## Headline change the reviewer must notice

**The package now has fifteen acceptance criteria (AC-1–AC-15), not fourteen.** The new criterion is AC-15, the behavioural identification test (correction 3). One objective was added (O-8). No criterion was removed and no existing criterion was renumbered. Any reference to "the 14 acceptance criteria" from the v1.0 delivery is superseded.

## The 12 required corrections

### 1. Streak inconsistencies — resolved

**What was wrong in v1.0:** the package said "no streak in the prototype" in some places and contradicted itself in others: §3.1 row 7 said a wrong elimination means "streak resets (no streak exists in the prototype)" — a reset of something that does not exist; §3.1 row 16 put an inert "streak indicator slot" in the prototype HUD; §8.3 listed OD-07 as "win 300 + streak +25" under decisions that affect Phase 3 balance/tuning.

**What changed in v1.1:**
- §3.1 row 7: "No streak exists in the prototype, so there is no streak to reset — the online streak-reset rule (OD-06) applies only in Phase 6."
- §3.1 row 16 (HUD): the inert slot is removed. The HUD has **no streak indicator** of any kind; the streak bonus + indicator moved to the "leaves out" column (online row 20, Phase 6).
- §3.2 Scoring row: "no streak, no streak counter, no streak reset" + "first to 300 therefore means exactly three correct eliminations."
- AC-7: criterion, verification, and pass condition all state "no streak, no streak counter, no streak indicator, no streak reset", with code inspection as the check.
- AC-9 and Stage 3.6: first to 300 stated as exactly three correct eliminations with no streak.
- AC-10: "no streak indicator of any kind" added to the HUD rules.
- §8.3: OD-07 now reads "win 300 only — the streak bonus +25 is online-only, Phase 6, and has no Phase 3 effect."
- §11.1 unit tests assert "no streak state exists"; §11.2 adds "No streak tests."

**Verification:** `grep -i streak` over v1.1 returns only (a) the online-only column/row pointers, (b) "no streak…" statements, and (c) the §9 NOT list. The phrases "streak resets" and "streak indicator slot" return zero hits.

### 2. AC-7 second-human test fixture — added

**What was wrong in v1.0:** AC-7's "scripted playtest: one correct…" could not genuinely verify a +100 human elimination, because the prototype has only one real human tester and no second human-controlled pigeon existed to eliminate.

**What changed in v1.1:** AC-7 now defines a **second-human test fixture** (test-only): a scripted pigeon entity flagged in the test harness as human-controlled, spawned by the headless integration test and by a debug command in the editor build only, driven by a recorded input script through the same player-controller code path as the human tester, so it exhibits the identification tells I-1–I-5 and I-7 (§3.4) exactly as a second human would. Its human flag is visible ONLY to the test harness (assertions and the test log); it is never rendered, never shown in the HUD, and never sent to any other system. It is disabled in the normal prototype build (test-only build flag) and cannot appear in the acceptance playthrough. Its identity is revealed to the tester only after the shot, from the test log. AC-7's pass condition is now "+100 on the fixture pigeon, −50 on the NPC, 0 on a miss and on being eliminated." The fixture is also referenced from Stage 3.6 work, Stage 3.7 work, §11.1 (integration tests + fixture definitions), and AC-15.

### 3. Identification method + behavioural test — added

**What was wrong in v1.0:** the package prohibited name tags, outlines, and icons (OD-21) but never defined how a player is supposed to identify a human-controlled pigeon instead, and no test verified that identification is possible.

**What changed in v1.1:**
- New **§3.4, "How a player identifies a human-controlled pigeon in the prototype" (PROPOSED — AWAITING USER APPROVAL)**, defining seven observable tells derived from rules already in the GDD — no new mechanic: I-1 flight/takeoff, I-2 scurry (3.8 m/s), I-3 deliberate perching, I-4 aiming posture, I-5 reaction to the observer, I-6 cooing (a cooing bird is an NPC; silence proves nothing), I-7 pecking pattern (labelled a weak tell; the strong tells are I-1, I-2, I-4). The section states explicitly that it does not approve OD-21, OD-12, or OD-23.
- New objective **O-8** (verified by AC-15).
- New **AC-15, Behavioural identification test**: three scripted rounds; each round places the second-human test fixture among 8–12 NPC placeholders at a seed-pile area; the tester observes for up to 60 s, then names the human-controlled pigeon before firing; the harness reveals the answer only after the tester commits; no identification aid enabled (verified against AC-10); pass is correct identification in at least 2 of 3 rounds; a failed round is recorded with the tells used and the tells absent, as tuning evidence for Phase 5 — not a reason to add an identification aid.
- Stage 3.7 work and exit, §11.4 acceptance output, and Appendix A traceability updated for AC-15.

### 4. Stage 3.5 dependencies — corrected

**What was wrong in v1.0:** Stage 3.5's entry was "Stage 3.2 exit passed" only, with no defined interface between the player controller and the NPC script, even though the scatter triggers depend on player movement and shots.

**What changed in v1.1:** both options the review offered were applied. (a) Stage 3.5's entry is now "Stages 3.2 and 3.3 exit passed". (b) Stage 3.5 work now defines the **player/NPC interaction interface**: the NPC script exposes (read-only) its current state, position, and current pile/perch; the player controller exposes (read-only) its position, movement state, shot events, and elimination events; interaction happens only through this contract, implemented as Godot signals; NPCs never read player identity, score, or camera state; player systems never read NPC identity (there is none). The §6 dependency line now reads "3.5 ← 3.2, 3.3".

### 5. Map verification — strengthened

**What was wrong in v1.0:** AC-2 was verified by "in-editor measurement + a top-down screenshot with the dimensions marked" — a screenshot is not a measurement, and there was no defined sampling for sightlines or cover spacing.

**What changed in v1.1:** AC-2 now requires a **headless measurement script** (Stage 3.2 work, committed with the stage) that writes a measurement table to the test log: (a) sightlines — a 5 m grid over the 70 m × 50 m footprint (15 × 11 = 165 sample points at 1.5 m eye height), from each point a ray to every spawn point (8) and every perch point (12+), recording every unobstructed ray longer than 30.0 m; (b) cover spacing — along four defined routes (street centreline, Roof A, Roof B, Roof C), the distance between consecutive hard-cover elements measured at 1 m intervals, recording the maximum gap per route. Pass: zero unobstructed sightline rays over 30.0 m (ray lengths to 0.1 m; placement tolerance ±0.2 m) and maximum cover gap ≤ 10.0 m on every route (tolerance ±0.5 m). The top-down screenshot is filed as an illustration only — it is explicitly not evidence. Stage 3.2 work and exit, and §11.1, updated to match.

### 6. Seedshot tests at 29 m, 30 m, 31 m — specified

**What was wrong in v1.0:** AC-6 said only "firing tests at measured distances (10 m, 29 m, 31 m)" with no fixture, no collision definition, and no tolerance.

**What changed in v1.1:** AC-6 now defines a **reproducible Seedshot fixture**: a fixed firing position (coordinates recorded in the test log) and three stationary fixture pigeons at exactly 29.0 m, 30.0 m, and 31.0 m, measured origin-to-origin, placement tolerance ±0.1 m. The pellet is a raycast clamped to 30.0 m from the muzzle; the hit test is against the target's collision capsule (the same capsule as the player pigeon). Three repeated trials at each distance, plus a near-range check at 10 m. Pass: hit on the capsule at 29.0 m and 30.0 m in all three trials each; no hit at 31.0 m in any trial; hit at 10 m; cooldown 8 s ±0.5 s. Stage 3.6 work and §11.1 fixture definitions updated to match.

### 7. Accelerated clock / scripted fixture for the 5-minute match — added

**What was wrong in v1.0:** AC-9 required "a full local match played end-to-end" with the tie-break "checked by a scripted score if needed" — no defined method existed to test the 5:00 timer, the first-to-300 end, or each tie-break step without playing full matches repeatedly.

**What changed in v1.1:** §11.1 now defines two test-only fixtures, and AC-9 requires them: (a) an **accelerated-clock fixture** — a debug time-scale parameter in the match state machine (test builds only) that advances the match timer at 60×, so a full 5:00 match completes in ~5 s of real time, with identical timer/win/end-state logic (only the clock rate changes); (b) a **scripted tie-break fixture** that sets the scoreboard to defined tied states and verifies each tie-break step in order. AC-9's pass condition requires the fixtures and the live playthrough to agree on the end state. Stage 3.7 work and §11.4 updated to match. Both fixtures are test-only and cannot appear in the acceptance playthrough build.

### 8. Stale "Blocks Phase 2" references (OD-02, OD-08, OD-21) — corrected

**What was wrong in v1.0:** the package carried the OD document's "Blocks Phase 2? Yes" flags forward (in the Part 6 chat delivery and by implication in §8.3) as if they were still operative. Phase 2 is Completed.

**What changed in v1.1:** §8.3 now carries an explicit correction note: the OD document's 'Blocks Phase 2? Yes' flags are historical — they described what Phase 2 needed before it was planned; Phase 2 is Completed (25 Dec 2026, commit `6244053f`), so no decision blocks Phase 2 any longer. For the three decisions named in review: OD-02's match-size rule was consumed by Phase 2 and is now a frozen test baseline for Phase 3; OD-08's tool data model was consumed by Phase 2 and is implemented in Phase 3 as the placeholder shot; OD-21's identity-data rule was consumed by Phase 2 (clients never receive identity data) and now governs the prototype HUD (AC-10). The OD document itself was **not** edited — the Master Plan, GDD, and OD document are untouched per the user's restriction — so the authoritative current status of these flags lives in §8.3. `grep "Blocks Phase 2"` over v1.1 returns only this correction note and the OD-14 clarification (correction 10).

### 9. Listen removed from Phase 3 testing and balance claims — done

**What was wrong in v1.0:** §8.3 listed OD-23 (Listen inclusion) under decisions that "shape the greybox" and OD-12 (Listen limits) under decisions that "affect Phase 3 through balance/tuning" — implying Listen has a Phase 3 test or balance role. It has none.

**What changed in v1.1:** OD-12 and OD-23 are moved to the "Deferred — not Phase 3" group, with explicit text: no Listen test, no Listen balance claim, no LISTEN button in the prototype, no Listen behaviour in any prototype system. The only Phase 3 trace of Listen is the verified absence of the LISTEN button (AC-10). Stage 3.6 HUD work now says "no LISTEN button" explicitly. §11.2 adds "No Listen tests." `grep -i listen` over v1.1 returns only absence/deferred contexts.

### 10. OD-14 wording about Phase 2 and monetisation — clarified

**What was wrong in v1.0:** OD-14's "Blocks Phase 2? Yes, in the negative sense" was repeated without explanation, leaving it unclear what Phase 2 was blocked on.

**What changed in v1.1:** §8.3 now carries a clarification: the phrase meant only that Phase 2 had to record the no-store decision so it did not build a store. Phase 2 is Completed and the architecture contains no store, payment, or receipt system — the negative block is resolved, with the architecture itself as the evidence. No further action is required in Phase 3; monetisation remains deferred to post-MVP and the cosmetic store is in the NOT list (§9).

### 11. Codemagic account/config evidence separated from iOS pipeline validation — done

**What was wrong in v1.0:** Stage 3.1's "Pipeline proof in this stage" blurred the line: it said the pipeline was "proved up to the unsigned-export step" and that an unsigned Mac export "is attempted only if it needs no paid account" — implying a partially validated pipeline.

**What changed in v1.1:** the line is unblurred everywhere it appeared. Stage 3.1 now has two separately labelled items: (a) **account and configuration evidence** (Codemagic account exists, free tier confirmed, `codemagic.yaml` present — this proves only that the account and the configuration exist; it is NOT iOS pipeline validation); (b) **iOS pipeline validation: NOT performed in Phase 3** (unsigned Mac export, signed build, TestFlight are Phase 10 gates; the unsigned export is not attempted in Phase 3). The same separation is now in P3-14 (the Linux export is not pipeline validation either), P3-15 ("Phase 3 proves nothing about the iOS pipeline"), §2.2, §7.2, PR-9, §11.2, the Stage 3.1 exit (pipeline validation status recorded as NOT validated, Phase 10 gate), and the roadmap proposal §3 stage 3.1 row ("Codemagic account + config only — not pipeline validation").

### 12. Approval sequence made unambiguous — done

**What was wrong in v1.0:** the approval language was spread across the header, §10.4, §12, and the roadmap proposal §§4–5 in slightly different words, leaving room to read planning-package approval as implementation approval.

**What changed in v1.1:** the identical four-step sequence now appears in the package header, §10.4, §12, and the roadmap proposal §§1, 4, and 5:

1. **Planning package approval** permits only two things: (a) applying the agreed planning/documentation updates — the roadmap proposal applied to Master Plan §5/§10 and the ledger session entry; and (b) holding the kickoff confirmations (§10.4). It permits nothing else.
2. **Kickoff** confirms the proposed test baselines by name (OD-02, OD-04, OD-05, OD-06, OD-08) and the setup decisions (AD-01 Godot pin, AD-02 bundle ID, the placeholder-shot choice, the working method). Confirming them as a test baseline does not approve them as final game decisions.
3. **Phase 3 implementation requires a separate explicit approval after kickoff.** Planning-package approval is not implementation approval.
4. **No installation, download, repository creation, coding, or push happens before that implementation approval.** Stage 3.1 begins only after it.

## Additional inconsistency found and fixed in the same pass (not in the original twelve)

**P3-17, scope glint:** v1.0 said "Phase 3 playtest verifies the feel" of the scope glint — but the glint is online-only (row 25) and is not in the prototype, so no Phase 3 playtest can verify its feel. v1.1 corrects it: the glint's feel cannot be verified in Phase 3; when the glint lands in Phase 6, adjust the glint duration first, not the scope-in time. The tuning note is preserved, not deleted.

## Exact changed sections

**Planning package (`Phase-3-Greybox-Prototype-Planning-Package.md`, 529 → 571 lines, +42):** header/status (§12 sequence pointer); P3-14, P3-15, P3-17; §2.2 iOS row; §3.1 rows 7 and 16; §3.2 Scoring row; new §3.4 (identification method, tells I-1–I-7); new objective O-8; §5 intro (fifteen criteria); AC-2, AC-6, AC-7, AC-9, AC-10; new AC-15; Stage 3.1 (work, pipeline-evidence row, exit); Stage 3.2 (work, exit); Stage 3.5 (entry, work — interaction interface, dependency line "3.5 ← 3.2, 3.3"); Stage 3.6 (work); Stage 3.7 (work, exit); §7.2 Codemagic row; PR-9; §8.3 (three groupings + 'Blocks Phase 2' correction note + OD-14 clarification); §10.4 (heading, item 5); §11.1 (unit tests, integration tests, fixture definitions); §11.2 (three new not-tested items); §11.4 (acceptance output); §12 (renamed "Roadmap and approval sequence", four-step sequence); Appendix A (two new traceability rows); Appendix B (this report listed as a source).

**Roadmap proposal (`Phase-3-Roadmap-Proposal.md`, 68 → 69 lines, +1):** header version; §1 items 2 and 3; §2 Phase 3 row; §3 stage 3.1 row; §4 (baselines + all 27 decisions; implementation approval); §5 step 4 (four-step sequence).

**Unchanged in both files:** every value, filename, requirement, and reference not listed above — including all 18 prototype rows' values, all stage efforts (~17–30 focused days), all risks PR-1–PR-10, all dependencies D-1–D-6, the complete NOT list (§9), and the phase-status table.

## Files and hashes

| File | Version | Lines | SHA-256 |
|---|---|---|---|
| `Phase-3-Greybox-Prototype-Planning-Package.md` (v1.0, delivered) | v1.0 | 529 | `85fec2c8d3d4a5724ba13452492a4d9f9fb27fcf436af40327463658715c4d96` |
| `Phase-3-Greybox-Prototype-Planning-Package.md` (v1.1, this revision) | v1.1 | 571 | `e410e5d83e4a5759751fbddbe3c022cd1fab94a233951098293df8895075fc51` |
| `Phase-3-Roadmap-Proposal.md` (v1.0, delivered) | v1.0 | 68 | `6111973b1d07b5bf9081a8c45cc194efe27fc866005c04f12a5a29e38a115026` |
| `Phase-3-Roadmap-Proposal.md` (v1.1, this revision) | v1.1 | 69 | `696c08c81f80fce0caf3b547e1d2aeb974acc96770dbe06b9a2f873f2e41debc` |
| `Pigeon_Game_Phase_3_Revision_1_Complete.zip` (v1.1 package + proposal + 2 diffs) | v1.1 | — | `6fb993e03f6c3da3a00d72a6307a12998d2260d6a116bb04c9ac9b94b26aba6b` |

Diffs (in `workspace/pigeon-game/rev3.1/`): `phase3-rev3.1.diff` (package, +81/−39 lines over 316 diff lines) and `phase3-rev3.1-proposal.diff` (proposal, +10/−9 lines over 65 diff lines). Both diffs were read back in full; every change in them is one of the edits listed above — no unintended change was found.

## What was NOT changed

- The Master Plan, the Progress Ledger, the GDD, the MVP Scope, the Open Decisions document, and all Phase 0–2 files are untouched. Their SHA-256 hashes were re-verified and match the values recorded at delivery (GDD `552a0f4a…`, Open Decisions `b8e2ddcd…`, MVP Scope `f1c538ba…`, Ledger `140c6100…`, architecture original `0297d893…`, ADR original `3c5e0ba9…`, Risks original `7f9a7c30…`).
- All 27 open decisions (OD-01–OD-27) and all five gameplay baselines (OD-02, OD-04, OD-05, OD-06, OD-08) remain **PROPOSED — AWAITING USER APPROVAL**. The new §3.4 identification method is labelled PROPOSED and derives from existing GDD behaviour rules; it approves nothing and adds no mechanic. The count of PROPOSED labels in the package went from 12 to 13 (the new §3.4 heading) — no PROPOSED label was removed and no gameplay item was newly marked APPROVED.
- No GDD approved decision was changed, silently or otherwise. The approved decisions (Master Plan §3: humans control pigeons, NPCs coexist, identify/eliminate humans, scoring, cameras, greybox-first, phase order) are untouched.
- No installation, download, repository creation, code, or GitHub push happened in this revision. The v1.0 files in `workspace/pigeon-game/` are untouched; the v1.1 files live in `workspace/pigeon-game/rev3.1/` as working copies.

## Verification performed for this revision

1. All 51 edits applied by script with exact-match assertions (each old string required to occur exactly once; the script aborts on any mismatch). All 51 passed.
2. `grep -i streak` over v1.1: only online-only pointers and "no streak…" statements. "streak resets" and "streak indicator slot": zero hits.
3. `grep -i listen` over v1.1: only absence/deferred contexts.
4. `grep "Blocks Phase 2"` over v1.1: only the correction note and the OD-14 clarification, both quoted as historical.
5. `grep -i "pipeline"` over v1.1: the account/config-vs-validation separation is present in every place it appeared in v1.0.
6. AC-15 present in §3.4, O-8, §5 intro, the AC table, Stage 3.7, §11.1, §11.4, and Appendix A. "fourteen" returns zero hits.
7. Stage dependency line reads "3.5 ← 3.2, 3.3".
8. Both diffs read back in full; every hunk maps to one of the edits listed above.
9. All v1.0 and Phase 0–2 file hashes re-verified unchanged; v1.1 hashes computed fresh.
10. Nothing was pushed to GitHub. The repository status is unchanged: `emo412/pigeon-game-docs`, branch `main`, latest commits `6244053f` (Phase 2 Rev 2.3) and `bf5f1f1e` (ledger).

## Status after this revision

Phase 0 Completed, Phase 1 Completed, Phase 2 Completed. Phase 3 planning package v1.1 (Revision 1) delivered for review — **not approved**. Phase 3 implementation Not Started. Phases 4–11 Not Started. The next step is the user's (and the independent reviewer's) decision on v1.1. If v1.1 is approved, only the planning/documentation updates and kickoff are permitted; implementation still needs a separate explicit approval after kickoff.

*End of correction report.*
