# Pigeon Game — Phase 3 Planning Package, Revision 4 Correction Report

**Document:** `Pigeon_Game_Phase_3_Revision_4_Correction_Report.md`
**Date:** 25 December 2026
**Revision:** v1.4 (Revision 4), superseding v1.3 (Revision 3, delivered 25 Dec 2026 18:04)
**Status:** **REVISION — AWAITING USER REVIEW.** Nothing in this revision is approved. Nothing has been applied to the Master Plan, the Progress Ledger, the GDD, the architecture, or any other project file. No installation, download, repository creation, code, or push to main has happened. This revision is not package approval and not implementation approval.

## What happened

The v1.3 Phase 3 planning package (Revision 3, delivered 25 Dec 2026 18:04 and published for independent review on GitHub branch `phase-3/revision-3-review`, commit `31487b83`) was reviewed. The overall structure was found acceptable, but the package was **not approved**. Three issues were identified. All three are addressed in this revision. No additional inconsistency was found in the same pass.

## Headline changes the reviewer must notice

1. **The second sweep no longer "catches" every narrow corridor.** v1.3 said a sightline corridor narrower than 5 m that falls between the first grid's points "is caught by the second" — a guarantee. v1.4 says the second sweep only improves sampling coverage: a narrow corridor *may* be caught, but this is not guaranteed, and both sweeps can still miss sightlines. The 305-point sampling method itself is unchanged.
2. **Cover gaps are now physical gaps.** v1.3 recorded one position per element (the first interval where it appears) and called the distance between those points the gap — which is not the physical gap, because it includes the first element's own extent. v1.4 records each distinct element as an interval (start and end position along the route) and defines each gap as the distance from the previous element's end to the next element's start, with the full intervals and gaps in the measurement table so a reviewer can independently recompute the maximum.
3. **The v1.3 report's stale publication sentence is corrected here.** The v1.3 correction report said publication to its review branch "is a separate step after this report" — but Revision 3 had already been committed to that branch by the time anyone read the report there. This report states the accurate facts: Revision 3 was committed to branch `phase-3/revision-3-review` (commit `31487b83`, 25 Dec 2026 18:04), from main, with main untouched, no merge, and not approved. The v1.3 report file itself is not rewritten — it is the historical record of Revision 3 — so the correction lives here, in this report. This report's own publication wording is written to stay accurate the same way (see Correction 3).

No count and no stage changed: still fifteen acceptance criteria (AC-1–AC-15), still seven stages, still ~17–30 focused days.

## The 3 required corrections

### 1. AC-2 — Sightline sampling claim (second sweep is not a guarantee) — corrected

**What was wrong in v1.3:** AC-2 verification (a) said: "PLUS a second sweep with the same grid offset by 2.5 m in x and y (14 × 10 = 140 sample points; 305 points total), so a sightline corridor narrower than 5 m that falls between the first grid's points is caught by the second." That states a guarantee — every corridor narrower than 5 m that the first grid misses is caught by the second. It is not true: the offset grid is itself a sample, and a corridor can fall between the sample points of both grids. The limitation paragraph already admitted that a corridor narrower than 2.5 m could fall between points of both sweeps, so the guarantee sentence contradicted the limitation in the same paragraph.

**What changed in v1.4:**
- The sentence now reads: "PLUS a second sweep with the same grid offset by 2.5 m in x and y (14 × 10 = 140 sample points; 305 points total), which improves sampling coverage: a sightline corridor narrower than 5 m that falls between the first grid's points may be caught by the second — but this is not guaranteed. Both sweeps can still miss sightlines: a corridor that falls between the sample points of both grids is not detected, because this is sampled verification, not exhaustive proof."
- Nothing else in the sightline method changed: the 5 m grid (15 × 11 = 165 points at 1.5 m eye height), the 2.5 m offset second sweep (14 × 10 = 140 points), the 305-point total, the ray targets (8 spawn points and 12+ perch points), the "sampled verification, not proof" statement, and the Phase 7 future-validation limitation ("Unsampled sightlines remain unverified; they are a recorded prototype limitation (AC-14) and a future validation item for Phase 7 map work") are all preserved exactly as in v1.3.

**Verification:** `grep "is caught by the second"` over v1.4 returns zero hits. The only remaining "caught by the second" is "may be caught by the second — but this is not guaranteed". `grep "Both sweeps can still miss sightlines"` and `grep "not exhaustive proof"` each return one hit, in AC-2 verification (a). `grep "305 points total"` and `grep "future validation item for Phase 7 map work"` each return one hit — the method and the limitation are intact.

### 2. AC-2 — Physical cover-gap measurement (end-to-start, intervals recorded) — corrected

**What was wrong in v1.3:** the cover measurement recorded, per element, a single position — "the first interval at which the element is present" — and defined a gap as "the along-route distance between two consecutive recorded elements". The distance between two first-presence points is not the physical gap: it includes the first element's own along-route extent, so the recorded "gap" overstates the open distance and a reviewer cannot tell where one element ends and the next begins. The table recorded "every element position and every gap", but a single position per element is not enough to recompute a physical gap.

**What changed in v1.4:**
- Each distinct hard-cover element is now recorded as a **route-wise interval**: the along-route start position (the first interval at which the element is present) and the along-route end position (the last interval at which the element is present). Two elements that touch or overlap along the route are recorded as one element.
- A **gap** is now a physical distance along the route with no hard cover, calculated from the previous element's end position to the next element's start position. The gap from the route start to the first element's start position and the gap from the last element's end position to the route end are also gaps.
- The **maximum physical gap** for the route is the largest of these gaps. The measurement table records, per route, every element interval (start and end position) and every calculated gap — not just the maximum — so a reviewer can independently recompute the maximum physical gap from the table.
- The AC-2 pass now reads "maximum physical cover gap ≤ 10.0 m on each of the four sampled routes R1–R4 (tolerance ±0.5 m)".
- The hard-cover element definition itself is unchanged (solid element ≥ 0.5 m above the walking surface, footprint in the 2 m corridor centred on the route centreline), the four sampled routes R1–R4 are unchanged, and no claim is made that they represent every possible movement route — the pass still ends "this verifies the four sampled routes only, not every possible movement route".

**Verification:** `grep "records the along-route position of each hard-cover element"` (the v1.3 single-point recording) over v1.4 returns zero hits. `grep "previous element's end position to the next element's start position"`, `grep "route-wise interval"`, and `grep "independently recompute the maximum physical gap"` each return one hit, in AC-2 verification (b). `grep "maximum physical gap"` returns two occurrences (definition + recompute sentence). `grep "on every route"` and `grep "every route"` still return zero hits. The cover rule itself (maximum gap ≤ 10.0 m, tolerance ±0.5 m) is unchanged; only what is measured and recorded has changed.

### 3. Correction Report — stale publication wording — corrected

**What was wrong in v1.3:** the v1.3 correction report's "What was NOT changed" section said: "The v1.3 files live in `workspace/pigeon-game/rev3.3/` as working copies; publication to a separate GitHub review branch (`phase-3/revision-3-review`) is a separate step after this report, with main unchanged and no merge." That sentence was true when the report was written, but it went stale the moment Revision 3 was published: a reader opening the report on its review branch reads that publication "is a separate step" when the report is already sitting on that branch. The same staleness applied to the v1.1 report's "Nothing was pushed to GitHub" and the v1.2 report's identical "separate step" sentence.

**What changed in v1.4:**
- The accurate facts about Revision 3 are stated here, in this report: Revision 3 was committed to the separate GitHub review branch `phase-3/revision-3-review` on 25 Dec 2026 18:04, commit `31487b83e60828cece9b9bbb293df113a4127bb9`, from main `bf5f1f1e2284abfb51e338aec3720bd3962096a0`. Main is untouched. There was no merge. Revision 3 was not approved — it is a review branch only.
- The v1.3 correction report file itself (`Pigeon_Game_Phase_3_Revision_3_Correction_Report.md`, SHA-256 `22f68319ad149fae5fd4f8ae0280b0c93446182ae5737a2114749f29c62eed3a`) is **not** edited: it is the historical record of Revision 3, its hash is part of the v1.3 delivery record, and rewriting a published, hash-recorded review artifact would break that record. The correction to its wording lives here, in this Revision 4 report, not in a rewrite of the old file.
- This report's own publication wording is written so it does not go stale the same way. Its "What was NOT changed" section states the publication as part of this revision's delivery — "The v1.4 files are published for review on the separate GitHub review branch (`phase-3/revision-4-review`) as part of this revision's delivery; the commit hash is recorded in the delivery message and the sync record. Main is unchanged; there is no merge; publication is not an approval." — instead of describing publication as a step that follows the report.

**Verification:** The v1.3 report file's SHA-256 was re-verified unchanged (`22f68319…`) after this revision. The branch and commit named above were read back from GitHub during the Revision 3 verification (branch head `31487b83`, parent `bf5f1f1e`, all three files SHA-256-verified, main still at `bf5f1f1e`).

## Exact changed sections

**Planning package (`Phase-3-Greybox-Prototype-Planning-Package.md`, 571 lines, unchanged count):** header version; AC-2 verification (a) second-sweep sentence; AC-2 verification (b) cover measurement definition; AC-2 pass ("maximum physical cover gap"); §12 (intro line, Phase 3 bullet); Appendix B (this report listed as a source).

**Roadmap proposal (`Phase-3-Roadmap-Proposal.md`, 69 lines, unchanged count):** header version + companion; §1 item 2; §2 Phase 3 row. No other proposal text changed — v1.4 was required because the proposal's companion reference must track the amended package (its §5 closing line: "If the user amends the package, this proposal is revised to match before it is applied").

**Unchanged in both files:** every value, filename, requirement, and reference not listed above — including all 18 prototype rows' values, all fifteen acceptance criteria count, all stage efforts (~17–30 focused days), all risks PR-1–PR-10, all dependencies D-1–D-6, the complete NOT list (§9), the phase-status table, the 305-point sampling method (165 + 140), the four route coordinates R1–R4, the Phase 7 future-validation limitation, the approval sequence (unchanged since v1.3), and the five baselines and 27 open decisions (all still PROPOSED). No gameplay rule, proposed baseline, open decision, game scope, or Phase 0–2 content changed.

## Files and hashes

| File | Version | Lines | SHA-256 |
|---|---|---|---|
| `Phase-3-Greybox-Prototype-Planning-Package.md` (v1.3, Revision 3) | v1.3 | 571 | `05d45c2218c5658adffd72427d7a978a048e56a04e3aaadae9c18685cd633b8f` |
| `Phase-3-Greybox-Prototype-Planning-Package.md` (v1.4, this revision) | v1.4 | 571 | `386305901f897305cd4da0c46420323722a19fca0ec5b9419644c3f578c72c0b` |
| `Phase-3-Roadmap-Proposal.md` (v1.3, Revision 3) | v1.3 | 69 | `a4d8edbcd8a411f34ef321da84ecdfba92cd1b8e977241a06f0842adcf859a55` |
| `Phase-3-Roadmap-Proposal.md` (v1.4, this revision) | v1.4 | 69 | `965ebe0cd4c676a238b79ed114ba23bd1dcfeb158265d2c36d618e64d0c33489` |
| `Pigeon_Game_Phase_3_Revision_4_Complete.zip` (v1.4 package + proposal + 2 diffs) | v1.4 | — | `dffb376cdc4f588e36ffd40a024c1dfa3ef4e30d5dc333bd6444b2c90ce740bf` |

Diffs (in `workspace/pigeon-game/rev3.4/`): `phase3-rev3.4.diff` (package, 41 diff lines) and `phase3-rev3.4-proposal.diff` (proposal, 33 diff lines). Both diffs were read back in full; every change in them is one of the edits listed above — no unintended change was found.

## What was NOT changed

- The Master Plan, the Progress Ledger, the GDD, the MVP Scope, the Open Decisions document, and all Phase 0–2 files are untouched. Their SHA-256 hashes were re-verified and match the values recorded at delivery (GDD `552a0f4a…`, Open Decisions `b8e2ddcd…`, MVP Scope `f1c538ba…`, Ledger `140c6100…`, architecture original `0297d893…`, ADR original `3c5e0ba9…`, Risks original `7f9a7c30…`). The v1.3 files in `workspace/pigeon-game/rev3.3/` are untouched.
- The v1.3 correction report file is not edited (see Correction 3): it is the historical record of Revision 3 and its hash (`22f68319…`) was re-verified unchanged after this revision.
- All 27 open decisions (OD-01–OD-27) and all five gameplay baselines (OD-02, OD-04, OD-05, OD-06, OD-08) remain **PROPOSED — AWAITING USER APPROVAL**. No gameplay rule, proposed baseline, open decision, or game scope changed. No PROPOSED label was removed and no gameplay item was newly marked APPROVED.
- No GDD approved decision was changed, silently or otherwise. The approved decisions (Master Plan §3: humans control pigeons, NPCs coexist, identify/eliminate humans, scoring, cameras, greybox-first, phase order) are untouched.
- No installation, download, repository creation, code, merge, or push to main happened in this revision. The v1.4 files are published for review on the separate GitHub review branch (`phase-3/revision-4-review`) as part of this revision's delivery; the commit hash is recorded in the delivery message and the sync record. Main is unchanged; there is no merge; publication is not an approval.
- Approval statuses are unchanged: the package is **NOT APPROVED**. This revision is not package approval and not implementation approval.

## Verification performed for this revision

1. All 11 edits applied by script with exact-match assertions (each old string required to occur exactly once; the script aborts on any mismatch). All 11 passed.
2. `grep "is caught by the second"` over v1.4: zero hits. The only remaining "caught by the second" is "may be caught by the second — but this is not guaranteed". `grep "Both sweeps can still miss sightlines"` and `grep "not exhaustive proof"`: one hit each, in AC-2 verification (a).
3. `grep "records the along-route position of each hard-cover element"` (the v1.3 single-point recording) over v1.4: zero hits. `grep "previous element's end position to the next element's start position"`, `grep "route-wise interval"`, and `grep "independently recompute the maximum physical gap"`: one hit each, in AC-2 verification (b).
4. `grep "on every route"` and `grep "every route"` over v1.4: zero hits. `grep "305 points total"` and `grep "future validation item for Phase 7 map work"`: one hit each — the method and the limitation are preserved.
5. This report's own publication wording (see "What was NOT changed") states the publication as part of this revision's delivery — it never describes publication as a step that follows the report. The stale wording is quoted only when discussing the v1.3 sentence (headline and Correction 3), never as a statement about v1.4's publication. The v1.3 report file's SHA-256 re-verified unchanged (`22f68319…`).
6. Both diffs read back in full; every hunk maps to one of the 11 edits listed above.
7. All v1.3 and Phase 0–2 file hashes re-verified unchanged; v1.4 hashes computed fresh.
8. No file was modified outside the two v1.4 working copies. No installation, download, game repository, code, merge, or push to main happened.

## Status after this revision

Phase 0 Completed, Phase 1 Completed, Phase 2 Completed. Phase 3 planning package v1.4 (Revision 4) prepared for review — **not approved**. Phase 3 implementation Not Started. Phases 4–11 Not Started. The next step is the user's (and the independent reviewer's) decision on v1.4. If v1.4 is approved, only the planning/documentation updates and kickoff are permitted; implementation still needs a separate explicit approval after kickoff, and Stage 3.1 begins only after that approval.

*End of correction report.*
