# Pigeon Game — Phase 3 Planning Package, Revision 5 Correction Report

**Document:** `Pigeon_Game_Phase_3_Revision_5_Correction_Report.md`
**Date:** 25 December 2026
**Revision:** v1.5 (Revision 5), superseding v1.4 (Revision 4, delivered 25 Dec 2026 18:10)
**Status:** **REVISION — AWAITING USER REVIEW.** Nothing in this revision is approved. Nothing has been applied to the Master Plan, the Progress Ledger, the GDD, the architecture, or any other project file. No installation, download, repository creation, code, or push to main has happened. This revision is not package approval and not implementation approval.

## What happened

The v1.4 Phase 3 planning package (Revision 4, delivered 25 Dec 2026 18:10 and published for independent review on GitHub branch `phase-3/revision-4-review`, head commit `d1ad0dff`) was reviewed. The overall structure was found acceptable, but the package was **not approved**. One sole required correction was identified: the AC-2 physical cover-gap measurement. It is addressed in this revision. No additional inconsistency was found in the same pass.

## Headline changes the reviewer must notice

1. **Exact geometry is now the required method.** v1.4 recorded each cover element's interval by walking the route at 1 m intervals — sampled positions that are not the element's true geometric boundaries. v1.5 calculates each element's exact intersection interval from its geometric footprint and the route centreline. The recorded interval is the true interval, and no measurement tolerance applies to it.
2. **The fallback is finer, bounded, and one-sided.** Where exact geometry is impractical, the fallback is now 0.25 m sampling (not 1 m) with a documented maximum possible measurement error of less than 0.5 m — and the error is one-sided: the recorded gap is never smaller than the true gap. The fallback can therefore only cause a false failure, never a false pass.
3. **The ±0.5 m tolerance on the 10.0 m threshold is removed.** v1.4's pass read "maximum physical cover gap ≤ 10.0 m (tolerance ±0.5 m)" without defining the tolerance's direction — and the tolerance did not even cover the 1 m method's own error (less than 2.0 m). v1.5 adds no tolerance to the threshold: for the exact-geometry method the computed gap is the true gap, and for the fallback a recorded gap ≤ 10.0 m guarantees a true gap ≤ 10.0 m. A recorded gap over 10.0 m fails, even by 0.1 m.

No count and no stage changed: still fifteen acceptance criteria (AC-1–AC-15), still seven stages, still ~17–30 focused days.

## The sole required correction

### AC-2 — Physical cover-gap measurement (exact geometry, bounded fallback, conservative pass)

**What was wrong in v1.4:** two defects. (a) The intervals were sampled, not geometric. The script "walk[ed] each route at 1 m intervals" and recorded each element's interval as the first and last interval at which the element was present. Those sampled positions are not the element's true boundaries: the true start lies up to 1 m before the first recorded position, and the true end up to 1 m after the last recorded position. The recorded interval understates the element's extent, and the recorded gap is therefore not the physical gap. (b) The pass condition did not enforce the threshold. It read "maximum physical cover gap ≤ 10.0 m … (tolerance ±0.5 m)" — a tolerance with no stated direction. Read as an allowance, it would permit a measured gap of up to 10.5 m to pass, i.e. a true gap over 10.0 m. And the tolerance did not even cover the method's own error: with a 1 m step, the recorded gap can overstate or understate the true gap by up to 2.0 m in total (up to 1 m at each end), so ±0.5 m was not an adequate statement of the measurement's accuracy in either direction.

**What changed in v1.5:**
- **Exact geometry is the required method.** For each element, the script calculates its exact intersection interval along the route — the along-route start and end positions over which the 2 m corridor intersects the element's geometric footprint — by analytic intersection of the footprint (its plan polygon and height, as built in the editor) with the route centreline. The interval so calculated is the element's true interval, not a sampled approximation, and no measurement tolerance applies to it. The gap is computed from the geometry as built, not from the specification coordinates; the ±0.5 m placement check in the pass column is a separate check that the built map matches the specification.
- **Sampling fallback (only if exact geometry is impractical).** If an element's footprint cannot be expressed exactly (for example freeform or organic geometry with no exact plan polygon), the script may instead walk the route at 0.25 m intervals and record, for every distinct hard-cover element, its route-wise interval (first and last interval at which the element is present; elements that touch or overlap are recorded as one). The fallback's maximum possible measurement error is documented in the table and is less than 0.5 m: with a 0.25 m step, a recorded interval can be shorter than the true interval by less than 0.25 m at each end, so a recorded gap overestimates the true gap by less than 0.5 m — and the error is one-sided (the recorded gap is never smaller than the true gap). The fallback can therefore only cause a false failure, never a false pass; a recorded gap over 10.0 m is a failure even if the true gap may be smaller, and the stage must then either add cover or use the exact-geometry method. No accuracy beyond the documented error is claimed for the fallback.
- **Gaps and recording (unchanged in form, now exact or bounded).** A gap is a physical distance along the route with no hard cover, calculated from the previous element's end position to the next element's start position; the gap from the route start to the first element's start position and the gap from the last element's end position to the route end are also gaps; the maximum physical gap is the largest of these gaps. The measurement table records, per route, the method used (exact geometry, or the sampling fallback with its 0.25 m step and less-than-0.5 m maximum error), every element interval (start and end position) and every calculated gap — not just the maximum.
- **Conservative pass.** The pass now reads: "maximum physical cover gap ≤ 10.0 m on each of the four sampled routes R1–R4 — no tolerance is added to the 10.0 m threshold: for the exact-geometry method the computed gap is the true gap, and for the sampling fallback the recorded gap is an upper bound on the true gap (overestimate less than 0.5 m), so a recorded gap ≤ 10.0 m guarantees a true gap ≤ 10.0 m; a recorded gap over 10.0 m fails, even by 0.1 m". The old "(tolerance ±0.5 m)" is gone. The remaining "±0.5 m" in the pass column ("measured within ±0.5 m") is the placement check for listed elements and route coordinates, not a tolerance on the gap threshold.
- **Reproduction, stated precisely.** A reviewer recomputes each gap as (next element's start − previous element's end), including (first element's start − 0) and (route length − last element's end), takes the largest, and compares it with the table's stated maximum — the two must agree exactly for the exact-geometry method, and must agree with the table's recorded gaps for the fallback. If any recomputed gap differs from the table, or any gap is missing, the measurement fails.
- **Consistency across the package.** Stage 3.2 Work, §11.1 fixture (e), and the §11.1 headless-integration row now say "cover-gap measurement (exact geometry preferred; sampling fallback per AC-2)" instead of "cover-spacing sampling", and fixture (e) states the fallback's error bound and its one-sidedness. The sightline half of fixture (e) is unchanged in substance: the sightline sweep remains sampled verification only.

**Verification (including an independent recomputation of the error bound):** the error bound was re-derived from first principles, not copied from the package text. With sampling step h, a recorded interval's start can be at most h after the true start and its end at most h before the true end, so a recorded gap (next recorded start − previous recorded end) overestimates the true gap by less than 2h, and each route-boundary gap by less than h; the error is one-sided because a recorded interval is always a subset of the true interval. For h = 0.25 m: 2h = 0.5 m, so the overestimate is strictly less than 0.5 m, and a recorded gap ≤ 10.0 m therefore guarantees a true gap ≤ 10.0 m. For the v1.4 step h = 1 m: 2h = 2.0 m — the old method's own error (less than 2.0 m) exceeded its stated ±0.5 m tolerance, confirming the reviewer's finding that the tolerance did not adequately define threshold enforcement. `grep "1 m intervals"` over v1.5 returns zero hits; `grep "cover gap ≤ 10.0 m on each of the four sampled routes R1–R4 (tolerance"` returns zero hits; `grep "cover-spacing sampling"` returns zero hits; `grep "Exact geometry is the required method"`, `grep "no tolerance is added to the 10.0 m threshold"`, and `grep "independently recompute"` (in the reproduction paragraph) each return one hit, in AC-2 verification (b); `grep "0.25 m"` returns two hits (AC-2 (b) and fixture (e)); the remaining "±0.5 m" occurrences are the two placement checks only.

## Exact changed sections

**Planning package (`Phase-3-Greybox-Prototype-Planning-Package.md`, 571 lines, unchanged count):** header version; AC-2 verification (a) — "cover-spacing sampling below" → "cover-gap measurement below"; AC-2 verification (b) — the whole cover measurement definition (exact geometry required, sampling fallback, error bound, gap definition, table contents, reproduction procedure); AC-2 pass — conservative threshold (no tolerance added); Stage 3.2 Work; §11.1 headless-integration row; §11.1 fixture (e); §12 (intro line, Phase 3 bullet); Appendix B (this report listed as a source).

**Roadmap proposal (`Phase-3-Roadmap-Proposal.md`, 69 lines, unchanged count):** header version + companion; §1 item 2; §2 Phase 3 row. No other proposal text changed — v1.5 was required because the proposal's companion reference must track the amended package (its §5 closing line: "If the user amends the package, this proposal is revised to match before it is applied").

**Unchanged in both files:** every value, filename, requirement, and reference not listed above — including all 18 prototype rows' values, all fifteen acceptance criteria count, all stage efforts (~17–30 focused days), all risks PR-1–PR-10, all dependencies D-1–D-6, the complete NOT list (§9), the phase-status table, the routes R1–R4 and their coordinates, the 305-point sightline method (165 + 140) and its limitations (sampled verification, Phase 7 future validation), the approval sequence (unchanged since v1.3), and the five baselines and 27 open decisions (all still PROPOSED). No gameplay rule, proposed baseline, open decision, game scope, or Phase 0–2 content changed.

## Files and hashes

| File | Version | Lines | SHA-256 |
|---|---|---|---|
| `Phase-3-Greybox-Prototype-Planning-Package.md` (v1.4, Revision 4) | v1.4 | 571 | `386305901f897305cd4da0c46420323722a19fca0ec5b9419644c3f578c72c0b` |
| `Phase-3-Greybox-Prototype-Planning-Package.md` (v1.5, this revision) | v1.5 | 571 | `63b2e0e7e682cdeb0ea76115fcc29d9043dd4cb7f1c8d4f634232628ee998838` |
| `Phase-3-Roadmap-Proposal.md` (v1.4, Revision 4) | v1.4 | 69 | `965ebe0cd4c676a238b79ed114ba23bd1dcfeb158265d2c36d618e64d0c33489` |
| `Phase-3-Roadmap-Proposal.md` (v1.5, this revision) | v1.5 | 69 | `3be46ff17d2cc37134ca43c2330dca276bfaf7273c9d5ed6de4113df8f76241d` |
| `Pigeon_Game_Phase_3_Revision_5_Complete.zip` (v1.5 package + proposal + 2 diffs) | v1.5 | — | `a9a06c880b1c5ca40f534d485b87563bd043a3de9cb39810e2d3129fecd333e6` |

Diffs (in `workspace/pigeon-game/rev3.5/`): `phase3-rev3.5.diff` (package, 65 diff lines) and `phase3-rev3.5-proposal.diff` (proposal, 33 diff lines). Both diffs were read back in full; every change in them is one of the edits listed above — no unintended change was found.

## What was NOT changed

- The Master Plan, the Progress Ledger, the GDD, the MVP Scope, the Open Decisions document, and all Phase 0–2 files are untouched. Their SHA-256 hashes were re-verified and match the values recorded at delivery (GDD `552a0f4a…`, Open Decisions `b8e2ddcd…`, MVP Scope `f1c538ba…`, Ledger `140c6100…`, architecture original `0297d893…`, ADR original `3c5e0ba9…`, Risks original `7f9a7c30…`). The v1.4 files in `workspace/pigeon-game/rev3.4/` are untouched.
- The routes R1–R4 and their coordinates are unchanged. The 305-point sightline method and its limitations are unchanged.
- All 27 open decisions (OD-01–OD-27) and all five gameplay baselines (OD-02, OD-04, OD-05, OD-06, OD-08) remain **PROPOSED — AWAITING USER APPROVAL**. No gameplay rule, proposed baseline, open decision, or game scope changed. No PROPOSED label was removed and no gameplay item was newly marked APPROVED.
- No GDD approved decision was changed, silently or otherwise. The approved decisions (Master Plan §3: humans control pigeons, NPCs coexist, identify/eliminate humans, scoring, cameras, greybox-first, phase order) are untouched.
- No installation, download, repository creation, code, merge, or push to main happened in this revision. The v1.5 files are published for review on the separate GitHub review branch (`phase-3/revision-5-review`) as part of this revision's delivery; the commit hash is recorded in the delivery message and the sync record. Main is unchanged; there is no merge; publication is not an approval.
- Approval statuses are unchanged: the package is **NOT APPROVED**. This revision is not package approval and not implementation approval.

## Verification performed for this revision

1. All 14 edits applied by script with exact-match assertions (each old string required to occur exactly once; the script aborts on any mismatch). All 14 passed.
2. The error bound was independently re-derived (see the correction section above): with step h, recorded gap − true gap ∈ [0, 2h); for h = 0.25 m the overestimate is strictly less than 0.5 m and one-sided, so recorded ≤ 10.0 m guarantees true ≤ 10.0 m. The v1.4 step h = 1 m gives an error of less than 2.0 m, which exceeded its stated ±0.5 m tolerance — confirming the reviewer's finding.
3. `grep "1 m intervals"` over v1.5: zero hits. `grep "cover gap ≤ 10.0 m on each of the four sampled routes R1–R4 (tolerance"`: zero hits. `grep "cover-spacing sampling"`: zero hits.
4. `grep "Exact geometry is the required method"`, `grep "no tolerance is added to the 10.0 m threshold"`: one hit each, in AC-2 verification (b). `grep "0.25 m"`: two hits (AC-2 (b) and fixture (e)). The remaining "±0.5 m" occurrences are the two placement checks only.
5. `grep "305 points total"` and `grep "future validation item for Phase 7 map work"`: one hit each — the sightline method and its limitation are preserved. The route coordinates R1–R4 were confirmed unchanged in the diff read-back.
6. Both diffs read back in full; every hunk maps to one of the 14 edits listed above.
7. All v1.4 and Phase 0–2 file hashes re-verified unchanged; v1.5 hashes computed fresh.
8. No file was modified outside the two v1.5 working copies. No installation, download, game repository, code, merge, or push to main happened.

## Status after this revision

Phase 0 Completed, Phase 1 Completed, Phase 2 Completed. Phase 3 planning package v1.5 (Revision 5) prepared for review — **not approved**. Phase 3 implementation Not Started. Phases 4–11 Not Started. The next step is the user's (and the independent reviewer's) decision on v1.5. If v1.5 is approved, only the planning/documentation updates and kickoff are permitted; implementation still needs a separate explicit approval after kickoff, and Stage 3.1 begins only after that approval.

*End of correction report.*
