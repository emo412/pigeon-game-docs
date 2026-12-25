# Pigeon Game — Phase 3 Planning Package, Revision 3 Correction Report

**Document:** `Pigeon_Game_Phase_3_Revision_3_Correction_Report.md`
**Date:** 25 December 2026
**Revision:** v1.3 (Revision 3), superseding v1.2 (Revision 2, delivered 25 Dec 2026 17:57)
**Status:** **REVISION — AWAITING USER REVIEW.** Nothing in this revision is approved. Nothing has been applied to the Master Plan, the Progress Ledger, the GDD, the architecture, or any other project file. No installation, download, repository creation, code, or push to main has happened. This revision is not package approval and not implementation approval.

## What happened

The v1.2 Phase 3 planning package (Revision 2, delivered 25 Dec 2026 17:57 and published for independent review on GitHub branch `phase-3/revision-2-review`, commit `ebaec19b`) was reviewed. The overall structure was found acceptable, but the package was **not approved**. Three remaining blockers were identified. All three are addressed in this revision. No additional inconsistency was found in the same pass.

## Headline changes the reviewer must notice

1. **The §12 "Next permitted action" bullet no longer says implementation begins on approval of this package.** v1.2's §12 bullet read "Phase 3 implementation begins only on the user's explicit approval of this package" — which contradicts the four-step sequence in the same section (package approval permits only planning updates and kickoff; implementation needs a separate explicit approval after kickoff). v1.3 replaces the bullet with the same text the roadmap proposal's §1 item 3 already carried, so the package and the proposal now agree word for word on what package approval authorises.
2. **AC-2 is now strictly sampled verification.** The 305-point grid is a sample, not proof: the criterion, the verification, and the pass condition all now say the result is "no unobstructed sightline over 30.0 m found in the sampled set" — never "no sightline over 30 m" unqualified. Cover spacing is now defined measurably (hard-cover element, 2 m corridor, consecutive-element gaps recorded in full), and the pass covers the four sampled routes only — never "every route".
3. **AC-15's conclusion is now explicitly limited to the fixture.** The randomised fixture test is unchanged, but the package no longer presents it as identification of a human-controlled pigeon. Every place that named the test's subject now says "randomised scripted fixture", and the limitation — fixture behaviour only, not real-human identification, recorded in the limitations list (AC-14), future validation in a Phase 6 multi-human playtest — is written into AC-15 itself and into §11.4's acceptance output.

No count and no stage changed: still fifteen acceptance criteria (AC-1–AC-15), still seven stages, still ~17–30 focused days.

## The 3 required corrections

### 1. Approval sequence (§12 contradictory sentence) — corrected

**What was wrong in v1.2:** §12 carried two different statements about what package approval authorises. The four-step sequence (steps 1–4) said: planning-package approval permits only the planning/documentation updates and the kickoff confirmations; Phase 3 implementation requires a separate explicit approval after kickoff; no installation, download, repository creation, coding, or push happens before that implementation approval; Stage 3.1 begins only after it. But the "Next permitted action" bullet in the same section said: "Phase 3 implementation begins only on the user's explicit approval of this package" — which reads as if approving this package authorises implementation. The roadmap proposal's §1 item 3 — which is the same "Next permitted action" text the ledger would receive — already carried the correct wording, so the package and its own proposal disagreed with each other.

**What changed in v1.3:**
- §12's "Next permitted action" bullet now reads: "*Planning-package approval permits only the agreed planning/documentation updates and kickoff; Phase 3 implementation requires a separate explicit approval after kickoff. No installation, download, repository creation, coding, or push is authorised before that implementation approval. Stage 3.1 begins only after it.*" — identical, word for word, to the roadmap proposal's §1 item 3.
- The §12 intro line and Phase 3 bullet now reference v1.3 Revision 3.
- Nothing else in the sequence changed, because nothing else contradicted it. The header, §10.4 item 5, §12 steps 1–4, Stage 3.1 Entry, and the roadmap proposal §§1 and 5 were checked and already state the same sequence: (1) package approval permits only planning/documentation updates and kickoff; (2) kickoff confirms baselines and setup decisions (confirmation only, no installs); (3) implementation requires a separate explicit approval after kickoff; (4) no installation, download, repository creation, coding, or push happens before that approval, and Stage 3.1 begins only after it.

**Verification:** `grep "explicit approval of this package"` over v1.3 returns zero hits in both files. The §12 bullet text and the proposal §1 item 3 text were compared as strings — identical. `grep` for the sequence's key phrases ("separate explicit approval after kickoff", "separately approves Phase 3 implementation", "separate Phase 3 implementation approval granted") returns the header, Stage 3.1 Entry, §10.4 item 5, §12 (bullet + step 3), and the proposal §§1 and 5 — all stating the same order.

### 2. AC-2 map verification (305-point overclaim + cover measurement) — corrected

**What was wrong in v1.2:** two overclaims. (a) Sightlines: AC-2's criterion said "no sightline longer than 30 m" and its pass said "zero unobstructed sightline rays over 30.0 m in the sampled set" — read together, the criterion presents the sampled result as if the map has no sightline over 30 m anywhere, when the measurement only samples 305 points at one eye height, to spawn/perch points. The limitation paragraph existed, but the criterion and pass still stated the unqualified conclusion. (b) Cover: the verification said the script "measures the distance to the nearest hard-cover element …, recording the maximum gap per route" — "distance to the nearest element" is not a measurement of the gap between consecutive elements, and "hard-cover element" had no definition (no lateral bound, no record of element positions), so a reviewer could not reproduce the maximum gap from the measurement table. And the pass said "maximum cover gap ≤ 10.0 m on every route", claiming the four sampled routes prove every possible movement route complies.

**What changed in v1.3:**
- Sightlines, everywhere the claim appears: the criterion now reads "no unobstructed sightline over 30.0 m found in the sampled set (AC-2 is sampled verification, not proof of every sightline)"; the verification now opens with "**This is sampled verification, not proof:** it establishes that no unobstructed ray over 30.0 m exists in the sampled set; it does not prove that no sightline over 30.0 m exists anywhere on the map"; the pass now reads "zero unobstructed sightline rays over 30.0 m found in the sampled set … — this is sampled verification only, not proof that no sightline over 30.0 m exists anywhere on the map". The same qualification is now in §3.1 row 14, the §3.2 Map row, and Stage 3.2 work.
- The limitation is extended: "Unsampled sightlines remain unverified; they are a recorded prototype limitation (AC-14) and a future validation item for Phase 7 map work."
- Cover measurement, now genuinely measurable: a **hard-cover element** is defined as any solid map element at least 0.5 m above the walking surface whose footprint intersects the 2 m-wide corridor centred on the route centreline (1 m either side). The script walks each route at 1 m intervals, at the route's height, and records the along-route position of each hard-cover element (the first interval at which the element is present). A **gap** is the along-route distance between two consecutive recorded elements; the gaps from the route start to the first element and from the last element to the route end are also gaps. The **maximum gap** is the largest of these gaps. The measurement table records, per route, every element position and every gap — not just the maximum — so a reviewer can recompute the maximum from the table.
- Scope of the cover claim: the criterion, Stage 3.2 work, and the pass now say the cover rule is verified on "the four sampled routes R1–R4" only; the pass adds "— this verifies the four sampled routes only, not every possible movement route". §3.1 row 14 carries the same scope ("AC-2 verifies these four only, not every possible movement route").
- §11.1 fixture (e) now ends: "Both are sampled verification only: the sightline sweep proves nothing about unsampled sightlines, and the four sampled routes prove nothing about unsampled movement routes (see AC-2)."
- §11.4 now states that the limitations list includes the AC-2 sampled-verification limitation (unsampled sightlines unverified; four sampled routes only).

**Verification:** `grep "on every route"` over v1.3 returns zero hits; `grep "every route"` returns zero hits; `grep "every possible"` returns only the two negation contexts ("not every possible movement route"). `grep -o "no sightline…"` returns only the two "not proof that no sightline … exists anywhere on the map" sentences. The sightline rule itself (no unobstructed ray over 30.0 m in the sampled set) and the cover rule (maximum gap ≤ 10.0 m) are unchanged; only what the result is claimed to establish has changed. The 305-point sampling (165 + 140) and the four route coordinates R1–R4 are unchanged from v1.2.

### 3. AC-15 identification test (conclusion limited to the fixture) — done

**What was wrong in v1.2:** the randomised fixture test itself was sound, but the package presented its conclusion as identification of a human-controlled pigeon: AC-15's criterion said "A tester can identify the human-controlled pigeon by observed behaviour alone", O-8 said the same, and §3.4's test line said AC-15 "verifies that a tester can identify the human-controlled pigeon by these tells alone". The test's subject is a scripted fixture — its behaviour is drawn from a fixed set of tells (I-1–I-5, I-7) by a seeded random number generator — so passing it demonstrates identification of randomised scripted fixture behaviour, not identification of a real human opponent, who can deceive, choose novel routes, and time their actions in ways no script covers.

**What changed in v1.3:** the randomised test is kept exactly as specified in v1.2 (three rounds, fresh profile per round, seeded RNG, different seed per round, at least two strong tells, tester names a logged tell, pass at least 2 of 3 rounds). Only the claim about what it proves is corrected, in every place it appears:
- AC-15 criterion: "A tester can identify the randomised scripted fixture (the test-harness stand-in for a human-controlled pigeon — see the limitation below) by observed behaviour alone…"
- AC-15 verification now carries the recorded limitation: "**What this test does NOT prove (recorded limitation):** the fixture is scripted — its behaviour is drawn from a fixed set of tells (I-1–I-5, I-7) by a seeded random number generator. A real human can behave in ways the fixture cannot (deception, novel routes, timing and choices a real player makes). Passing AC-15 demonstrates identification of randomised scripted fixture behaviour only; it does not prove a tester can identify a real human-controlled pigeon in a live match. Real-human identification is a prototype limitation, recorded in the limitations list (AC-14), and a future validation requirement: a multi-human playtest in Phase 6, when real opponents exist (the Phase 5 10-second NPC believability test is a separate gate and does not cover this)."
- AC-15 pass now ends: "Passing AC-15 is evidence about the fixture only — see the limitation in the verification column."
- O-8 now reads "the randomised scripted fixture (stand-in for a human-controlled pigeon)" and carries the parenthetical "(AC-15's limitation: this does not prove real-human identification — see AC-15.)"
- §3.4's test line now reads: AC-15 "verifies that a tester can identify the randomised scripted fixture by these tells alone, with no aids enabled — it does not prove identification of a real human-controlled pigeon (see AC-15's recorded limitation)."
- §11.1 fixture (a) now adds: "The fixture is a scripted stand-in, not a real human: AC-15's conclusion is limited to identification of randomised scripted fixture behaviour (see AC-15's recorded limitation)."
- §11.4 now states that the limitations list includes the AC-15 real-human identification limitation (fixture only, not real humans).

**Verification:** `grep -i "real-human\|real human"` over v1.3 returns the limitation in AC-15 (verification + pass), O-8, §3.4, §11.1 fixture (a), and §11.4 — all stating the same limit. No place in v1.3 presents AC-15 as proof of real-human identification: the remaining phrase "names the human-controlled pigeon" in AC-15's verification describes the tester's action (naming the bird they identify as the human-controlled one — the fixture is flagged human-controlled in the test harness), not the test's conclusion. The test procedure, the randomisation, the pass bar (at least 2 of 3 rounds), and the 60 s observation window are unchanged.

## Exact changed sections

**Planning package (`Phase-3-Greybox-Prototype-Planning-Package.md`, 571 lines, unchanged count):** header version; §3.1 row 14; §3.2 Map row; §3.4 test line; O-8; AC-2 (criterion, verification (a) and (b), pass); AC-15 (criterion, verification, pass); Stage 3.2 Work; §11.1 fixture definitions (a) and (e); §11.4 (limitations-list contents); §12 (intro line, Phase 3 bullet, "Next permitted action" bullet); Appendix B (this report listed as a source).

**Roadmap proposal (`Phase-3-Roadmap-Proposal.md`, 69 lines, unchanged count):** header version + companion; §1 item 2; §2 Phase 3 row. The proposal's sequence text (§1 item 3, §5 step 4) was already correct and is unchanged — v1.3 was required because the proposal's companion reference must track the amended package (its §5 closing line: "If the user amends the package, this proposal is revised to match before it is applied").

**Unchanged in both files:** every value, filename, requirement, and reference not listed above — including all 18 prototype rows' values, all fifteen acceptance criteria count, all stage efforts (~17–30 focused days), all risks PR-1–PR-10, all dependencies D-1–D-6, the complete NOT list (§9), the phase-status table, the 305-point sampling and the four route coordinates R1–R4, the AC-15 test procedure and pass bar, and the five baselines and 27 open decisions (all still PROPOSED). No gameplay rule, proposed baseline, game scope, or Phase 0–2 content changed.

## Files and hashes

| File | Version | Lines | SHA-256 |
|---|---|---|---|
| `Phase-3-Greybox-Prototype-Planning-Package.md` (v1.2, Revision 2) | v1.2 | 571 | `71df397d4145f7cb9e5d9c2b97ffdba3839a43b9f8a892a72c7d2864580e7507` |
| `Phase-3-Greybox-Prototype-Planning-Package.md` (v1.3, this revision) | v1.3 | 571 | `05d45c2218c5658adffd72427d7a978a048e56a04e3aaadae9c18685cd633b8f` |
| `Phase-3-Roadmap-Proposal.md` (v1.2, Revision 2) | v1.2 | 69 | `48a2473c09b135c595729b702fb777d30fc4f820ffb7d285129e38a8de6d8fa6` |
| `Phase-3-Roadmap-Proposal.md` (v1.3, this revision) | v1.3 | 69 | `a4d8edbcd8a411f34ef321da84ecdfba92cd1b8e977241a06f0842adcf859a55` |
| `Pigeon_Game_Phase_3_Revision_3_Complete.zip` (v1.3 package + proposal + 2 diffs) | v1.3 | — | `04593d7160e3977b5a3ac52dd59e1f88183186ad8a28419cb328a524b12190ae` |

Diffs (in `workspace/pigeon-game/rev3.3/`): `phase3-rev3.3.diff` (package, 114 diff lines) and `phase3-rev3.3-proposal.diff` (proposal, 33 diff lines). Both diffs were read back in full; every change in them is one of the edits listed above — no unintended change was found.

## What was NOT changed

- The Master Plan, the Progress Ledger, the GDD, the MVP Scope, the Open Decisions document, and all Phase 0–2 files are untouched. Their SHA-256 hashes were re-verified and match the values recorded at delivery (GDD `552a0f4a…`, Open Decisions `b8e2ddcd…`, MVP Scope `f1c538ba…`, Ledger `140c6100…`, architecture original `0297d893…`, ADR original `3c5e0ba9…`, Risks original `7f9a7c30…`). The v1.2 files in `workspace/pigeon-game/rev3.2/` are untouched.
- All 27 open decisions (OD-01–OD-27) and all five gameplay baselines (OD-02, OD-04, OD-05, OD-06, OD-08) remain **PROPOSED — AWAITING USER APPROVAL**. No gameplay rule, proposed baseline, or game scope changed. No PROPOSED label was removed and no gameplay item was newly marked APPROVED.
- No GDD approved decision was changed, silently or otherwise. The approved decisions (Master Plan §3: humans control pigeons, NPCs coexist, identify/eliminate humans, scoring, cameras, greybox-first, phase order) are untouched.
- No installation, download, repository creation, code, merge, or push to main happened in this revision. The v1.3 files live in `workspace/pigeon-game/rev3.3/` as working copies; publication to a separate GitHub review branch (`phase-3/revision-3-review`) is a separate step after this report, with main unchanged and no merge.
- Approval statuses are unchanged: the package is **NOT APPROVED**. This revision is not package approval and not implementation approval.

## Verification performed for this revision

1. All 24 edits applied by script with exact-match assertions (each old string required to occur exactly once; the script aborts on any mismatch). All 24 passed.
2. `grep "explicit approval of this package"` over v1.3: zero hits in both files. The §12 bullet and the proposal §1 item 3 were compared as strings — identical.
3. The approval sequence was checked in all five places the review named (header, §10.4 item 5, §12 bullet + steps 1–4, Stage 3.1 Entry, roadmap proposal §§1 and 5) — all state the same order.
4. `grep "on every route"` and `grep "every route"` over v1.3: zero hits. `grep "every possible"` returns only the two negation contexts ("not every possible movement route"). `grep -o "no sightline…"` returns only the two "not proof that no sightline … exists anywhere on the map" sentences.
5. `grep -i "real-human\|real human"` over v1.3 returns the limitation in AC-15 (verification + pass), O-8, §3.4, §11.1 fixture (a), and §11.4 — all stating the same limit. A full `grep -i "prov"` scan found no remaining overclaim: the surviving "prove/proves" uses are Master Plan quotes, the DONE > PERFECT principle, the iOS-pipeline "proves nothing" separation, and the cooing "silence proves nothing" rule.
6. Both diffs read back in full; every hunk maps to one of the 24 edits listed above.
7. All v1.2 and Phase 0–2 file hashes re-verified unchanged; v1.3 hashes computed fresh.
8. No file was modified outside the two v1.3 working copies. No installation, download, game repository, code, merge, or push to main happened.

## Status after this revision

Phase 0 Completed, Phase 1 Completed, Phase 2 Completed. Phase 3 planning package v1.3 (Revision 3) prepared for review — **not approved**. Phase 3 implementation Not Started. Phases 4–11 Not Started. The next step is the user's (and the independent reviewer's) decision on v1.3. If v1.3 is approved, only the planning/documentation updates and kickoff are permitted; implementation still needs a separate explicit approval after kickoff, and Stage 3.1 begins only after that approval.

*End of correction report.*
