# Phase 3 — Roadmap Update Proposal

**Document:** `Phase-3-Roadmap-Proposal.md`
**Version:** v1.2 — Revision 2 (25 December 2026). Supersedes v1.1 (Revision 1, delivered 25 Dec 2026 17:40). Revised together with the planning package v1.2; see the Revision 2 correction report for the changes.
**Date:** 25 December 2026
**Status:** **PROPOSAL ONLY — NOT AN APPROVED CHANGE.** Nothing in this file has been applied to the Master Project Plan or the Progress Ledger. It is applied only if the user approves it.
**Companion document:** `Phase-3-Greybox-Prototype-Planning-Package.md` (the full Phase 3 plan this roadmap proposal goes with — v1.2, Revision 2)

---

## 1. What this proposal changes

Exactly three things in the roadmap (Master Plan §5 and §10):

1. **Phase 2 → Completed** (25 Dec 2026). Revision 2.3 passed the technical architecture review, was pushed in one commit (`6244053f14d6ff8c8f5c67477f3139224632dbf9`, 25 Dec 16:57), all four files were read back from GitHub and SHA-256-verified, and the ledger update was pushed separately (`bf5f1f1e2284abfb51e338aec3720bd3962096a0`, 25 Dec 17:02) and verified.
2. **Phase 3 → Planning package delivered (v1.2, Revision 2), awaiting approval.** The planning package (`Phase-3-Greybox-Prototype-Planning-Package.md`, v1.2 Revision 2) is delivered for review. Phase 3 **implementation** remains Not Started and begins only on the user's separate explicit approval after kickoff.
3. **Next permitted action →** *Planning-package approval permits only the agreed planning/documentation updates and kickoff; Phase 3 implementation requires a separate explicit approval after kickoff. No installation, download, repository creation, coding, or push is authorised before that implementation approval. Stage 3.1 begins only after it.*

## 2. Proposed phase-status table

| Phase | Name | Current status (ledger, 25 Dec 2026) | **Proposed status** | Evidence / output |
|---|---|---|---|---|
| 0 | Muse capability and environment audit | Completed | Completed (unchanged) | Phase-0 audit report, 25 Dec 2026 |
| 1 | Game Design Document | Completed | Completed (unchanged) | GDD v1.0 Rev 3, Open Decisions OD-01–OD-27, MVP Scope |
| 2 | Technical architecture | Completed | Completed (unchanged) | Architecture v1.3 Rev 2.3, ADRs 01–13, Risks; pushed as commit `6244053f`, verified |
| 3 | Greybox MVP prototype | Not Started | **Planning package delivered (v1.2, Revision 2) — awaiting approval; implementation Not Started** | `Phase-3-Greybox-Prototype-Planning-Package.md` v1.2 (this proposal's companion) |
| 4 | Pigeon character and animation | Not Started | Not Started (unchanged) | — |
| 5 | NPC pigeon AI | Not Started | Not Started (unchanged) | — |
| 6 | Online multiplayer | Not Started | Not Started (unchanged) | — |
| 7 | Environment and maps | Not Started | Not Started (unchanged) | — |
| 8 | Sound design | Not Started | Not Started (unchanged) | — |
| 9 | Lighting and atmosphere | Not Started | Not Started (unchanged) | — |
| 10 | iPhone optimization | Not Started | Not Started (unchanged) | — |
| 11 | QA, beta, and release preparation | Not Started | Not Started (unchanged) | — |

## 3. Proposed Phase 3 stage list (from the planning package §6)

For the roadmap record only — the detail lives in the planning package. Rough effort is a planning estimate, not a commitment.

| Stage | Name | Rough effort |
|---|---|---|
| 3.1 | Project setup (repo, Godot pin, setup script, Codemagic account + config only — not pipeline validation) | 1–2 focused days |
| 3.2 | Greybox environment "Rooftop Row" | 3–5 focused days |
| 3.3 | Placeholder pigeon + movement (flight state machine) | 5–8 focused days |
| 3.4 | Cameras (third-person + scope) | 2–3 focused days |
| 3.5 | NPC placeholders (5-state greybox) | 3–4 focused days |
| 3.6 | Placeholder Seedshot + scoring + match flow | 3–5 focused days |
| 3.7 | Playtest, fix pass, acceptance gate | 3–5 focused days |
| **Total** | | **~17–30 focused days (≈4–8 calendar weeks at 2–4 sessions/week)** |

## 4. What this proposal does NOT change

- No gameplay baseline or open decision is approved by this proposal. All five baselines (4–8 players, 5:00 matches, +100/−50, Seedshot) and all 27 open decisions (OD-01–OD-27) remain **PROPOSED — AWAITING USER APPROVAL**.
- No phase order, concept, or architecture decision changes.
- No file is modified by this proposal. The Master Plan, the GDD, the architecture, and the Progress Ledger are untouched.
- Phase 3 implementation is **not** authorised by this proposal. A separate explicit approval is required after kickoff before any installation, download, repository creation, coding, or push.

## 5. How this proposal is applied (only on approval)

If the user approves:

1. The phase-status table in Master Plan §10 and the Progress Ledger is updated to the table in §2 above.
2. The ledger's "Next permitted action" becomes the text in §1, item 3.
3. A ledger session entry records the planning package delivery and this proposal's approval, with the package's file hashes.
4. Phase 3 implementation still does not begin until the user separately approves it after kickoff. The approval sequence is: (1) planning-package approval permits only the updates in steps 1–3 above plus the kickoff confirmations (planning package §10.4); (2) kickoff confirms the proposed test baselines and setup decisions; (3) implementation requires a separate explicit approval after kickoff; (4) no installation, download, repository creation, coding, or push happens before that implementation approval. Stage 3.1 begins only after it — its entry condition (planning package §6, Stage 3.1) names the implementation approval explicitly.

If the user amends the package, this proposal is revised to match before it is applied.

*End of proposal. Nothing here is applied until the user approves it.*
