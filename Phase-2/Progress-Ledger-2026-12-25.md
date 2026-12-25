# Progress Ledger — Pigeon Multiplayer Game

**Source of truth:** `Pigeon_Game_Master_Project_Plan_v1.md` (v1.0). This ledger is the update record required by Plan §10. If this ledger and the Master Plan conflict, stop and identify the conflict — do not silently change the plan.

**Last updated:** 25 December 2026, 13:32 Asia/Dhaka
**Current phase:** Phase 2 — Technical Architecture
**Current phase status:** In Progress
**Overall project status:** Planning
**Last completed phase:** Phase 1 — Game Design Document (design baseline approved by the user 25 Dec 13:06; see note below — the five gameplay baselines remain PROPOSED)
**Next permitted action:** ChatGPT review of the Phase 2 deliverables, then user review and approval. Do not mark Phase 2 Completed before that approval. Do not advance to Phase 3 without explicit user approval. No installation, download, game project creation, coding, or Phase 3 work is authorised yet.

**Phase 1 approval note (25 Dec 13:06):** the user approved the Phase 1 design baseline and explicitly authorised moving forward to Phase 2, with the principle DONE > PERFECT (record known imperfections and move forward; revisit them when implementation or testing demonstrates a correction is necessary). Phase 1 is therefore Completed as a phase. The five gameplay baselines (4–8 human players, 5:00 matches, +100 correct elimination, −50 NPC elimination, Seedshot as the MVP tool) remain **PROPOSED — AWAITING USER APPROVAL** unless separately approved — approving the design baseline did not approve them.

## Phase status table

| Phase | Name | Status | Evidence / output |
|---|---|---|---|
| 0 | Muse capability and environment audit | Completed | `workspace/pigeon-game/Phase-0-Capability-and-Environment-Audit-2026-12-25.md` — corrected 25 Dec 11:47, approved by the user 25 Dec 12:01 |
| 1 | Game Design Document | Completed | `workspace/pigeon-game/GDD-v1.0.md`, `workspace/pigeon-game/GDD-Open-Decisions.md`, `workspace/pigeon-game/MVP-Scope.md` — drafted 25 Dec 12:05; second revision 12:43; third revision 12:58 (ChatGPT findings corrected); ledger synchronised 13:04 (commit 00373a25). **Design baseline approved by the user 25 Dec 13:06.** The five gameplay baselines remain PROPOSED — AWAITING USER APPROVAL. |
| 2 | Technical architecture | In Progress | `workspace/pigeon-game/Technical-Architecture-v1.0.md`, `workspace/pigeon-game/Architecture-Decision-Records.md`, `workspace/pigeon-game/Architecture-Risks-and-Open-Decisions.md` — drafted 25 Dec 13:12, awaiting ChatGPT review and user approval |
| 3 | Greybox MVP prototype | Not Started | — |
| 4 | Pigeon character and animation | Not Started | — |
| 5 | NPC pigeon AI | Not Started | — |
| 6 | Online multiplayer | Not Started | — |
| 7 | Environment and maps | Not Started | — |
| 8 | Sound design | Not Started | — |
| 9 | Lighting and atmosphere | Not Started | — |
| 10 | iPhone controls and optimization | Not Started | — |
| 11 | QA, beta, and release preparation | Not Started | — |

## Confirmed design decisions

- Camera: third-person movement + first-person/scope aiming.
- All human players control pigeons.
- NPC pigeons are AI-controlled.
- Human targets earn positive points; NPC/innocent targets incur a penalty.
- Development proceeds skeleton/greybox → systems/mechanics → polish.
- One phase at a time; user approval required to advance.
- Approved sequence: Phase 0 → Phase 1 (GDD) → Phase 2 (Technical Architecture) → Phase 3 (Greybox MVP). No installation before Phase 2.

No approved game design decision was changed by the 25 Dec 11:47 corrections.

## Corrected facts (25 Dec 11:47)

- **Masum's PC (user-supplied, previously established):** Windows 11 Pro 25H2; AMD Ryzen 5 5600G; 32 GB RAM; MSI A520M-A PRO; Integrated Radeon graphics; HP EX900 500GB NVMe + 128GB NVMe.
  - 32 GB RAM and NVMe storage are ample for Godot/Blender; integrated graphics only (no discrete GPU).
- **Mac ownership and availability: unconfirmed. Do not assume Masum owns a Mac.** This is an open question for Phase 2, not a blocker for Phase 1.
- **Phase 2-before-Phase 1 recommendation withdrawn.** The 11:45 audit's §8 proposed installing Godot/Blender before Phase 1. That is not the approved sequence and is withdrawn. Do not install Godot, Blender, export templates, or other software now.

## Open decisions

Record each decision here when resolved. Do not fill these in by assumption.
- Exact match size and duration.
- Exact aiming/elimination mechanic and tool.
- Scoring values and penalties.
- Respawn and match-end rules.
- Player progression, cosmetics, and monetization.
- Final game engine, backend, hosting, and networking model.
- Supported iPhone models and performance targets.
- Final art direction and map layouts.
- Mac / Xcode access for the iOS build step (Phase 2 question; Mac ownership unconfirmed).

## Blockers and risks

- Phase 0 capability and environment audit is completed and corrected. User approval was given 25 Dec 12:01. Phase 1 is Completed — design baseline approved by the user 25 Dec 13:06; Phase 2 is now In Progress.
- **Genuine architectural blocker (Phase 2, Risk R1): no Mac, no Xcode, no Apple Developer account on record.** An iPhone build cannot be produced, signed, or shipped without them. This blocks iOS build/signing/TestFlight/App Store (Phases 10–11) only — it does **not** block Phases 3–9. Recommended workaround: export the Xcode project headless on Linux, build + sign on Codemagic's free tier; Apple Developer Program $99/year when publishing is near.
- Final engine/backend selection is **decided as PROPOSED in Phase 2** (Godot 4.7.x + GDScript; Nakama self-hosted + headless Godot dedicated server; see `Technical-Architecture-v1.0.md` and `Architecture-Decision-Records.md` ADR-01–ADR-13). It becomes a decision only when the user approves Phase 2.
- Reference recording's detailed audio analysis could not be verified — audio exists and is loud, but speech/music were not transcribed (no local Whisper model; see Phase 0 report §2.3).
- No GPU / no display on Muse's VM — visual work must be headless on the VM or on a machine with a GPU/display.
- Blender and Godot are not installed on the current VM (VM replacement wiped system packages on 24→25 Dec); re-install is a **Phase 3 setup** step, not a Phase 2 step — Phase 2 authorises documentation and research only.
- **GitHub repository: `https://github.com/emo412/pigeon-game-docs`, branch `main`, PUBLIC.** Created by the user 25 Dec 12:44 as a private repository; the Muse GitHub App connection was verified 12:45 (authenticated as emo412; repo resolves, returns "409 Git Repository is empty"). First push 25 Dec 12:47 (commit 9e273b123777115c95dcdf9d537be4fe36e698cc, four Revision 2 files under `Phase-1/`); ledger re-push 25 Dec 12:52 (commit 15a8c1aa3922884bd91ef5ece9aff8ee2c53e83d). **Visibility changed to public by the user 25 Dec 12:52** (verified by an anonymous read of the repository page, which returned the full page). The provider created an empty README.md in a preceding "Initial commit" (9556077156f771ab6fb193209761639ca6d78f88) during initialisation; it is a 0-byte file at the repository root and was not selected by Muse.
- **ChatGPT 404 blocker — RESOLVED 25 Dec 12:52.** ChatGPT could not read the repository through its GitHub integration (404) while the repository was private. Making the repository public resolved it; the repository is now readable without authentication. This was an access limitation, not a repository problem.
- **Current review verdict: Phase 1 — APPROVED by the user (25 Dec 13:06).** The earlier ChatGPT verdict CHANGES REQUIRED (review, 25 Dec 12:56) was answered by the third revision (25 Dec 12:58), the four findings were verified as corrected by ChatGPT, and the ledger was synchronised (commit 00373a25, 25 Dec 13:04). The user then approved the Phase 1 design baseline and authorised Phase 2. Phase 1 is Completed. The five gameplay baselines remain PROPOSED — AWAITING USER APPROVAL.
- **Phase 2 review status:** deliverables drafted 25 Dec 13:12; ZIP reviewed by the user and ChatGPT, which authorises the GitHub push (25 Dec 13:31). The four reviewed files are on GitHub as commit 0384a728 (see the 13:32 session entry). Phase 2 remains In Progress until final review and user approval.

## Session log

### 25 Dec 2026, 11:45 Asia/Dhaka — Phase 0 audit (first version)
- Phase: 0
- Work performed: Read Master Project Plan v1.0 in full; audited VM (Ubuntu 24.04.5, 4 vCPUs, 7.8 GB RAM, 146 GB free, no GPU/display); inventoried installed tools and versions; verified network egress by HEAD only; inspected reference video directly (9.4 MB, 38.87 s, HEVC 720×1558 30 fps, AAC stereo) and extracted 39 frames to /tmp for inspection; ran FFmpeg loudness/silence analysis; searched Godot iOS export and Apple Developer Program sources.
- Files/outputs created: `workspace/pigeon-game/Phase-0-Capability-and-Environment-Audit-2026-12-25.md` (first version).
- Tests/evidence: Command output recorded in the report's Evidence log. No software installed, no file downloaded, no game project created.
- Decisions approved: None.
- Blockers/open questions: PC specs stated as unknown (incorrect — corrected 11:47); Mac ownership unknown.
- Status after session: Phase 0 — Waiting for Approval.
- Next permitted action: User review of Phase 0.

### 25 Dec 2026, 11:47 Asia/Dhaka — Phase 0 review corrections
- Phase: 0
- Work performed: Applied the user's three required corrections — (1) PC specs corrected to Windows 11 Pro 25H2 / Ryzen 5 5600G / 32 GB / MSI A520M-A PRO / Integrated Radeon / HP EX900 500GB + 128GB NVMe, in the Phase 0 report §§4.1, 4.3, 5, 6.1; (2) Phase 2-before-Phase 1 recommendation withdrawn, §8 replaced with the corrected sequence and proposed Phase 1 scope; (3) this Progress Ledger created/updated with Phase 0 Waiting for Approval, Phase 1 Not Started, next permitted action as above. Original audit findings preserved.
- Files/outputs created or changed: `workspace/pigeon-game/Phase-0-Capability-and-Environment-Audit-2026-12-25.md` (corrected); `workspace/pigeon-game/Progress-Ledger-2026-12-25.md` (created); `~/MEMORY.md` and `~/USER.md` PC-spec lines corrected to match.
- Tests/evidence: No installation, download, or development performed. No tool versions re-checked (no change to the VM since 11:45).
- Decisions approved: None — approval of Phase 0 is still pending.
- Blockers/open questions: Mac ownership/availability remains unconfirmed (Phase 2 question).
- Status after session: Phase 0 — Waiting for Approval; Phase 1 — Not Started.
- Next permitted action: User approval of Phase 0, followed by Phase 1 GDD — only on explicit authorisation.

### 25 Dec 2026, 12:01 Asia/Dhaka — Phase 0 approved; Phase 1 authorised
- Phase: 0 → 1
- Work performed: User formally approved Phase 0 and authorised Phase 1 (GDD) at 12:01. User confirmed the five baseline rules are acceptable as design proposals only, none user-approved yet.
- Decisions approved: Phase 0 — Completed. Phase 1 — authorised to begin.
- Status after session: Phase 0 — Completed; Phase 1 — In Progress.
- Next permitted action: Draft Phase 1 deliverables for user review.

### 25 Dec 2026, 12:05 Asia/Dhaka — Phase 1 GDD drafted (awaiting user review)
- Phase: 1
- Work performed: Drafted GDD in three parts (A–D, E–H, I–O) via three drafting agents, then assembled into `GDD-v1.0.md` (1,735 lines, 650 occurrences of the PROPOSED label). Created `GDD-Open-Decisions.md` (OD-01–OD-15) and `MVP-Scope.md` (35 features classified). Applied the user's labelling rule: all five baselines (4–8 players, 5:00 matches, +100 correct, −50 NPC, Seedshot) labelled PROPOSED — AWAITING USER APPROVAL throughout all three documents.
- Files/outputs created or changed: `workspace/pigeon-game/GDD-v1.0.md`; `workspace/pigeon-game/GDD-Open-Decisions.md`; `workspace/pigeon-game/MVP-Scope.md`; `workspace/pigeon-game/drafts/gdd-part1-A-D.md`, `gdd-part2-E-H.md`, `gdd-part3-I-O.md` (working drafts, retained); this ledger updated (Phase 0 Completed, Phase 1 In Progress).
- Tests/evidence: Cross-document consistency check run before assembly — all canonical numbers verified identical across parts (players 4/6/8, NPCs 24/30/36, 5:00 / 300, +100/−50/streak +25, Seedshot 8s/30m/2.5x/0.6s, walk 2.2 / run 3.8 / flight 7 m/s, respawn 5s / grace 3s, Rooftop Row 70m × 50m). Two contradictions found in Part 1 summaries and fixed to match Part 2 §F (hipfire allowed with 8° spread; movement while scoped 1.0 m/s, not stationary) — see GDD reconciliation log. No baseline presented as approved; no engine/backend/hosting selected.
- Decisions approved: None in this session — all GDD proposals await user approval.
- Blockers/open questions: 27 open decisions (OD-01–OD-27) need user approval/change/deferral; Mac ownership still unconfirmed (Phase 2 question).
- **Correction to the 12:05 entry (25 Dec 12:43):** the entry's claim "all canonical numbers verified identical across parts" is withdrawn. The second review (12:24) and three read-only audits (12:26–12:29) found contradictions spanning Parts 1/2/3 and the companion documents that the assembly check did not catch (scoped movement, kill feed, disconnect, lobby, XP, cosmetics, Listen, drinking, orientation, NPC ratios, OD cross-references, MVP inventory, phase scope). All were corrected in the second revision; see `Pigeon_Game_Phase_1_Revision_Report.md`.
- Status after session: Phase 0 — Completed; Phase 1 — In Progress (awaiting user review and approval of deliverables).
- Next permitted action: User review and approval of Phase 1 deliverables. Do not mark Phase 1 Completed before that approval. No installation, development, or Phase 2 work authorised.
- **Incident note, 25 Dec 12:06 — Blender reappeared on the VM without any Phase 1 action.** During QC, `command -v blender` returned `/usr/bin/blender` (Blender 4.0.2), although it was absent at the 11:44 Phase 0 audit and at the 11:48 correction check. Evidence: `/var/log/apt/history.log` shows an install starting 06:05:48 UTC (12:05:48 +06) run by the runtime's own `os-intent replay` process (PID 801, "preflight-opportunistic: os-intent replay: installed $pkg"), which restores packages recorded as installed before a VM replacement — Blender 4.0.2 had been installed on 24 Dec. No Phase 1 instruction, agent, or command installed it; it was not used for any Phase 1 work, no Blender file was created or opened, and no Godot or game project exists. It is recorded here so the record stays honest: Blender's presence on this VM is a runtime replay artifact, not a Phase 1 or Phase 2 installation, and it must not be treated as authorisation to use it or to start Phase 2.

### 25 Dec 2026, 12:24 Asia/Dhaka — Second review: verdict CHANGES REQUIRED
- Phase: 1
- Work performed: User reviewed the first-draft deliverables and returned verdict CHANGES REQUIRED. The Canonical Numbers section was a useful improvement, but contradictory descriptions remained elsewhere in the GDD. Required: revise all four deliverables — 10 mandatory corrections (scoped movement, kill feed, disconnect, lobby, XP, cosmetics, Listen, drinking, orientation, NPC ratios); Open Decisions cross-reference audit with missing decisions and block-vs-defer classification; MVP scope reconciliation (32 vs 35 feature discrepancy); and 7 global audits (numerical, gameplay-rule, control-to-mechanic, OD cross-reference, MVP inventory, phase-scope, label). Restrictions unchanged: documentation only; no installations, downloads, coding, or Phase 2 work; all five baseline proposals remain PROPOSED — AWAITING USER APPROVAL.
- Decisions approved: None.
- Status after session: Phase 1 — In Progress (second revision required).
- Next permitted action: Complete the second revision, then user review and approval of the revised deliverables.

### 25 Dec 2026, 12:26 Asia/Dhaka — GitHub push attempt (blocked, 403)
- Phase: 1
- Work performed: On the user's instruction, attempted to create a new private GitHub repository `pigeon-game-docs` and push the four latest Phase 1 documents under `Phase-1/`. GitHub connector verified connected as emo412; repository search found no existing `pigeon-game-docs`. `create_repository` failed with 403 "Resource not accessible by integration" (POST https://api.github.com/user/repos). No repository was created, nothing was pushed, no staging directory or commit was created. The user was told the remedy: create the empty private repository on github.com and select it for the Muse GitHub App, then the push will be retried.
- Files/outputs created or changed: None.
- Decisions approved: None.
- Blockers/open questions: GitHub App cannot create repositories on this account — user action required (see Blockers and risks).
- Status after session: Phase 1 — In Progress.

### 25 Dec 2026, 12:34–12:43 Asia/Dhaka — Phase 1 second revision (completed, awaiting user review)
- Phase: 1
- Work performed: Three read-only audit agents (12:26–12:29) audited all four deliverables (numerical/gameplay/controls; OD cross-references/MVP inventory/phase scope; plus the first two audits' findings). Applied all findings to the four documents via verified text replacements and section rewrites: the 10 mandatory corrections; 12 further contradictions (scope timing, score floor, peck/perch bands, scoreboard, leaver ranking, death-cam, grace-fire, spawn points 6→8, tie-break wording, terminology, control naming, label misuses); §O.6 cross-references corrected (8/8 were wrong) and 12 new open decisions added (OD-16–OD-27, total 27); GDD §N.2 and MVP-Scope.md rebuilt from one identical 37-row inventory (36 MVP + 1 post-MVP); Phase 3 placeholder subsets defined (12 animation states, 5-state greybox NPC). Ran the 7 global audits on the revised documents — all passed (numerical, gameplay-rule, control-to-mechanic, OD cross-reference, MVP inventory 37 vs 37 with zero diffs, phase-scope, label). Wrote `Pigeon_Game_Phase_1_Revision_Report.md` and re-packaged `Pigeon_Game_Phase_1_Review.zip` with the Revision 2 files.
- Files/outputs created or changed: `workspace/pigeon-game/GDD-v1.0.md` (1,808 lines, sha256 099aff2f2639951c534020b8efeea9b59db52850f417d256f4b1cfe7fc6992f1); `workspace/pigeon-game/GDD-Open-Decisions.md` (426 lines, sha256 2f459e7a6cbdb3eff3ff4a46724f10922b530ddae30355f6235670b077bff6b8); `workspace/pigeon-game/MVP-Scope.md` (125 lines, sha256 569beeaccb31a564707fef1112f4487ebad246c8a1e5734b5cbcfdd2fcec406b); `workspace/pigeon-game/Pigeon_Game_Phase_1_Revision_Report.md` (created); `workspace/pigeon-game/Pigeon_Game_Phase_1_Review.zip` (re-packaged); this ledger updated.
- Tests/evidence: 7 global audits run by grep and mechanical comparison on the revised files (see revision report §5 for counts). No installation, download, coding, or Phase 2 work performed. No baseline presented as approved.
- Decisions approved: None in this session — all GDD proposals and all 27 open decisions await user approval.
- Blockers/open questions: GitHub push still blocked (403) pending the user creating the repository; Mac ownership still unconfirmed (Phase 2 question).
- Status after session: Phase 0 — Completed; Phase 1 — In Progress (revised deliverables awaiting user review and approval).
- Next permitted action: User review and approval of the revised Phase 1 deliverables. Do not mark Phase 1 Completed before that approval. No installation, development, or Phase 2 work authorised.

### 25 Dec 2026, 12:46–12:47 Asia/Dhaka — Final verification; push authorised
- Phase: 1
- Work performed: On the user's authorisation (12:46), re-ran the global consistency check on the Revision 2 documents before pushing: all OD- references in the GDD resolve to real OD-01–OD-27 headings; MVP inventory is 37 rows in both GDD §N.2 and MVP-Scope.md with zero diffs in numbers, names, or classifications; no stale rule remains in force (0.2s scope-in: 0 in rules; 10s disconnect: 0; 60s queue: 0 as a rule; 6 spawn points: 0; constant-ratio claims: 0; kill feed as MVP behaviour: 0; "APPROVED …" misuses: 0). The four remaining grep hits were checked individually and are clean: "0.2s" survives only in the Revision 2 log (historical) and as the Seedshot audio charge-up time (§K.2), not scope-in; "spectator rejoin" survives only as negations and in the log of the deleted rule; "10 XP per correct" survives only in §M.3's note recording the deleted second XP system; the one "Phase 3 production animation" hit explicitly states Phase 3 does NOT deliver production animation. All five baseline proposals remain PROPOSED — AWAITING USER APPROVAL (GDD 638, Open Decisions 29, MVP-Scope 31, Ledger 2 occurrences).
- Files/outputs created or changed: this ledger updated (this entry).
- Decisions approved: None — the user authorised the push only; Phase 1 remains In Progress pending ChatGPT review and user approval.
- Blockers/open questions: None for the push; GitHub connection verified 12:45.
- Status after session: Phase 1 — In Progress; documents verified and ready to push.
- Next permitted action: Push the four revised documents to `emo412/pigeon-game-docs`, branch `main`, under `Phase-1/`, in one commit; verify the commit and read the uploaded files back.

### 25 Dec 2026, 12:47 Asia/Dhaka — Phase 1 Revision 2 pushed to GitHub
- Phase: 1
- Work performed: Pushed the four revised Phase 1 documents to `https://github.com/emo412/pigeon-game-docs`, branch `main`, under `Phase-1/`, in one commit (9e273b123777115c95dcdf9d537be4fe36e698cc, "Phase 1 (Revision 2): corrected GDD, Open Decisions, MVP Scope and Progress Ledger", 12:47:17 +06). Verified the commit via `list_commits` (head commit matches) and read all four files back from GitHub — sha256 of each read-back file matches the local file exactly (GDD 099aff2f…, Open Decisions 2f459e7a…, MVP-Scope 569beeac…, Ledger 8579dd23…). Write permission is proven by the successful push. Sync record saved at `workspace/pigeon-game/github-push.muse-github-snapshot-sync.json`. Note: the provider created an empty README.md in a preceding "Initial commit" (9556077156f771ab6fb193209761639ca6d78f88, 12:47:15 +06) during repository initialisation, as the snapshot-push procedure warned could happen; it was not selected by Muse and is a 0-byte file at the repository root. The GitHub copy of this ledger is the pre-push version — it does not contain this entry, which can only be written after the push; the local ledger is the authoritative record and this entry will travel with the next push.
- Files/outputs created or changed: `Phase-1/GDD-v1.0.md`, `Phase-1/GDD-Open-Decisions.md`, `Phase-1/MVP-Scope.md`, `Phase-1/Progress-Ledger-2026-12-25.md` (all on GitHub, branch `main`); local sync record `workspace/pigeon-game/github-push.muse-github-snapshot-sync.json`; staging directory `workspace/pigeon-game/github-push/` and manifest `workspace/pigeon-game/github-push-manifest` (retained for the next push).
- Decisions approved: None — the user authorised the push only; Phase 1 remains In Progress pending ChatGPT review of the uploaded documents and user approval.
- Blockers/open questions: None for the push. Mac ownership still unconfirmed (Phase 2 question).
- Status after session: Phase 0 — Completed; Phase 1 — In Progress (revised deliverables on GitHub, awaiting ChatGPT review and user approval).
- Next permitted action: ChatGPT review of the uploaded documents, then user review and approval. Do not mark Phase 1 Completed before that approval. No installation, development, or Phase 2 work authorised.

### 25 Dec 2026, 12:49 Asia/Dhaka — ChatGPT cannot read the private repository (404); ledger re-push
- Phase: 1
- Work performed: User reported that ChatGPT cannot read the private repository through its GitHub integration (404). This is an access limitation, not a repository problem: the repository is private and ChatGPT's integration has no access to it (it is not a collaborator and holds no token for it); the repository, branch, commit, and files are all verified present on GitHub (see 12:47 entry). This ledger is being pushed as a separate commit so the remote copy carries the 12:47 push entry and current truthful status. No gameplay decision status was changed — all five baseline proposals remain PROPOSED — AWAITING USER APPROVAL.
- Files/outputs created or changed: this ledger updated (this entry); to be pushed as `Phase-1/Progress-Ledger-2026-12-25.md` in a separate commit.
- Decisions approved: None.
- Blockers/open questions: ChatGPT review access is unresolved (see 12:49 review-access note below). Mac ownership still unconfirmed (Phase 2 question).
- Status after session: Phase 0 — Completed; Phase 1 — In Progress (revised deliverables on GitHub, awaiting ChatGPT review and user approval).
- Next permitted action: Push this updated ledger; verify all four remote files against the local versions by SHA-256; provide the user a secure review-access method for ChatGPT. Do not mark Phase 1 Completed before ChatGPT review and user approval. No installation, development, or Phase 2 work authorised.

### 25 Dec 2026, 12:52 Asia/Dhaka — Ledger re-push verified; repository now public
- Phase: 1
- Work performed: The updated ledger was pushed as a separate commit (15a8c1aa3922884bd91ef5ece9aff8ee2c53e83d, "Phase 1: update Progress Ledger with 12:47 push entry, ChatGPT access note and current status"). Head SHA was verified against the recorded 9e273b12 before pushing. After the push, all four remote files were read back from GitHub and verified against the authoritative local versions by SHA-256 — all four MATCH (GDD 099aff2f…, Open Decisions 2f459e7a…, MVP-Scope 569beeac…, Ledger a6eaef44…). Sync record updated with the second entry. The user then set the repository visibility to public; verified 12:52 by an anonymous read of https://github.com/emo412/pigeon-game-docs, which returned the full repository page (Phase-1/ folder, README.md, 3 commits). The earlier ChatGPT 404 was because the repository was private; as a public repository it is readable through GitHub integrations without authentication. The GitHub copy of this ledger does not contain this entry (it can only be written after the push); the local ledger is the authoritative record and this entry will travel with the next push. No gameplay decision status was changed.
- Files/outputs created or changed: `Phase-1/Progress-Ledger-2026-12-25.md` (on GitHub, branch `main`, commit 15a8c1aa); local sync record `workspace/pigeon-game/github-push.muse-github-snapshot-sync.json` (2 entries); this ledger updated (this entry).
- Decisions approved: None.
- Blockers/open questions: None for access — the repository is public and readable. Mac ownership still unconfirmed (Phase 2 question).
- Status after session: Phase 0 — Completed; Phase 1 — In Progress (revised deliverables on GitHub, public, awaiting ChatGPT review and user approval).
- Next permitted action: ChatGPT review of the uploaded documents, then user review and approval. Do not mark Phase 1 Completed before that approval. No installation, development, or Phase 2 work authorised.

### 25 Dec 2026, 12:56 Asia/Dhaka — ChatGPT review of all four documents: verdict CHANGES REQUIRED
- Phase: 1
- Work performed: ChatGPT completed its GitHub review of all four Phase 1 documents (now readable because the repository is public) and returned verdict CHANGES REQUIRED, with four findings: (1) flight/glide state-machine contradiction — critical (§E.3 vs §J.5 gave the Fly button opposite meanings); (2) random-target probability mathematics — the GDD used the human share of the whole flock as the random-hit probability, wrongly including the shooter's own pigeon; (3) Listen phase classification — online in row 24 but also in prototype rows 15–16; (4) ledger accuracy (timestamp, visibility/access status, stale 404 blocker, commit history, verdict, phase status). No gameplay proposal was approved or changed in status by this review.
- Decisions approved: None.
- Blockers/open questions: The four findings require a third revision before approval. Mac ownership still unconfirmed (Phase 2 question).
- Status after session: Phase 1 — In Progress (third revision required).
- Next permitted action: Complete the third revision, push all four corrected files in one commit, verify by SHA-256, then wait for ChatGPT's next review and user approval.

### 25 Dec 2026, 12:58 Asia/Dhaka — Phase 1 third revision (completed, awaiting re-review)
- Phase: 1
- Work performed: Applied all four ChatGPT findings. (1) Flight/glide: one canonical state machine now governs (§E.3, transitions 1–11) — press Fly to take off (1 s run-up on ground, instant from perch), hold Fly = powered flight, release Fly = glide, re-press mid-glide = resume flapping while stamina remains, stamina empty → glide automatically whatever the button does, holding with empty stamina has no effect, landing automatic (range + shallow angle, 0.5 s recovery), out-of-bounds → auto-glide as a separate non-steerable recovery state. Fixed in §§E.3, J.5, I.8, the canonical Movement row, and §N.2 row 3 / MVP-Scope row 3 notes. No flight numbers changed (7 m/s, 6 s stamina, 4 s recharge). (2) Probabilities: corrected to the targetable population (all birds minus the shooter) — 3/27 = 11.11%, 5/35 = 14.29%, 7/43 = 16.28%; expected values −33.33 / −28.57 / −25.58 points per random shot at +100/−50. The (A) flock-share vs (B) random-target-probability distinction is defined in §C.1 and used correctly in §F.2.8 and §F.2.10. Scoring values unchanged. (3) Listen: resolved as online-only — removed from §N.2 rows 15–16 and MVP-Scope rows 15–16; §D.5, §J.4, §J.5, and OD-23 now state the LISTEN button appears in the online HUD only. Phase 3 scope is not expanded. (4) Ledger: this entry and the 12:56 entry; timestamp, visibility (public, verified 12:52), 404 resolution, and commit history corrected. Final verification: re-read the changed sections and both short documents in full; global searches for conflicting flight/glide descriptions; probabilities and EVs recalculated by script; §N.2 vs MVP-Scope compared row by row (37 vs 37, zero diffs); all OD- references rechecked against OD-01–OD-27; all five baseline proposals rechecked as PROPOSED — AWAITING USER APPROVAL; global contradiction audit run (see revision notes in the GDD log).
- Files/outputs created or changed: `workspace/pigeon-game/GDD-v1.0.md`; `workspace/pigeon-game/GDD-Open-Decisions.md`; `workspace/pigeon-game/MVP-Scope.md`; this ledger; `workspace/pigeon-game/rev3-fix.py` (fix script, with pre-revision backups at `/tmp/GDD-v1.0-rev2.bak`, `/tmp/GDD-OD-rev2.bak`, `/tmp/MS-rev2.bak`).
- Tests/evidence: Fix script asserted each replacement matched exactly once (27 GDD + 1 OD + 4 MS replacements, all passed). Verification audits run by grep and mechanical comparison on the revised files. No installation, download, coding, or Phase 2 work performed. No baseline presented as approved.
- Decisions approved: None in this session — all GDD proposals and all 27 open decisions await user approval.
- Blockers/open questions: None for the push. Mac ownership still unconfirmed (Phase 2 question).
- Status after session: Phase 0 — Completed; Phase 1 — In Progress (revised deliverables awaiting ChatGPT re-review and user approval).
- Next permitted action: Push the four corrected files to `emo412/pigeon-game-docs`, branch `main`, under `Phase-1/`, in one commit; verify the commit and read the uploaded files back by SHA-256. Then wait for ChatGPT's next review and user approval. Do not mark Phase 1 Completed before that approval. No installation, development, or Phase 2 work authorised.

### 25 Dec 2026, 13:00 Asia/Dhaka — Phase 1 Revision 3 pushed to GitHub
- Phase: 1
- Work performed: Pushed the four corrected Phase 1 documents to `https://github.com/emo412/pigeon-game-docs`, branch `main`, under `Phase-1/`, in one commit (a9f046c9fa8515e94565c3f55bd403acefcc7ce0, "Phase 1 (Revision 3): flight state machine, random-target probabilities, Listen classification, ledger accuracy"). Head SHA was verified against the recorded 15a8c1aa before pushing. All four files were read back from GitHub and verified against the local versions by SHA-256 — all four MATCH (GDD 552a0f4a…, Open Decisions b8e2ddcd…, MVP-Scope f1c538ba…, Ledger d3483c85…). Sync record updated with the third entry. The GitHub copy of this ledger does not contain this entry (it can only be written after the push); the local ledger is the authoritative record and this entry will travel with the next push. No gameplay decision status was changed — all five baseline proposals remain PROPOSED — AWAITING USER APPROVAL.
- Files/outputs created or changed: `Phase-1/GDD-v1.0.md`, `Phase-1/GDD-Open-Decisions.md`, `Phase-1/MVP-Scope.md`, `Phase-1/Progress-Ledger-2026-12-25.md` (all on GitHub, branch `main`, commit a9f046c9); local sync record `workspace/pigeon-game/github-push.muse-github-snapshot-sync.json` (3 entries); staging directory and manifests retained for the next push.
- Decisions approved: None — the user authorised the push only; Phase 1 remains In Progress pending ChatGPT's next review and user approval.
- Blockers/open questions: None for the push. Mac ownership still unconfirmed (Phase 2 question).
- Status after session: Phase 0 — Completed; Phase 1 — In Progress (Revision 3 deliverables on GitHub, awaiting ChatGPT re-review and user approval).
- Next permitted action: ChatGPT's next review of the uploaded documents, then user review and approval. Do not mark Phase 1 Completed before that approval. No installation, development, or Phase 2 work authorised.

### 25 Dec 2026, 13:04 Asia/Dhaka — Revision 3 push: synchronization entry
- Phase: 1
- Work performed: Consolidated chronological record of the Revision 3 push, so the remote ledger carries the complete account. **Commit: a9f046c9fa8515e94565c3f55bd403acefcc7ce0** ("Phase 1 (Revision 3): flight state machine, random-target probabilities, Listen classification, ledger accuracy"), branch `main`, repository `https://github.com/emo412/pigeon-game-docs`, pushed 25 Dec 13:00 Asia/Dhaka. **Revision: 3.** **Four document paths pushed:** `Phase-1/GDD-v1.0.md`, `Phase-1/GDD-Open-Decisions.md`, `Phase-1/MVP-Scope.md`, `Phase-1/Progress-Ledger-2026-12-25.md`. **The four fixes:** (1) Flight/glide — one canonical state machine now governs (§E.3, transitions 1–11): press Fly to take off (1 s run-up on ground, instant from perch), hold Fly = powered flight, release Fly = glide, re-press mid-glide = resume flapping while stamina remains, stamina empty → glide automatically whatever the button does, holding with empty stamina has no effect, landing automatic (range + shallow angle, 0.5 s recovery), out-of-bounds → auto-glide as a separate non-steerable recovery state; no flight numbers changed (7 m/s, 6 s stamina, 4 s recharge). (2) Random-target probabilities — corrected to the targetable population (all birds minus the shooter): 3/27 = 11.11%, 5/35 = 14.29%, 7/43 = 16.28%; expected values −33.33 / −28.57 / −25.58 points per random shot at +100/−50; the (A) flock-share vs (B) random-target-probability distinction is defined in §C.1 and used correctly in §F.2.8 and §F.2.10; scoring values unchanged. (3) Listen classification — resolved as online-only: removed from §N.2 rows 15–16 and MVP-Scope rows 15–16; §D.5, §J.4, §J.5, and OD-23 state the LISTEN button appears in the online HUD only; Phase 3 scope not expanded. (4) Ledger accuracy — timestamp, public visibility (verified 12:52), ChatGPT 404 resolution, and commit history corrected. **Verification results:** before the push, the global flight/glide search found no contradictory phrasing; probabilities and EVs were recalculated by script and match; §N.2 vs MVP-Scope compared 37 vs 37 with zero diffs; all OD- references resolve to real OD-01–OD-27 headings; no APPROVED misuses and all five baseline proposals remain PROPOSED — AWAITING USER APPROVAL. After the push, all four files were read back from GitHub and verified against the local versions by SHA-256 — **all four MATCH**: GDD-v1.0.md `552a0f4af5e3d6518d3cf2184eb4cbcb9e04ef485862aee74dcebd0cb1a175f6`; GDD-Open-Decisions.md `b8e2ddcd4c49d1e0e329b66b8ae242e80aff4c15b259aad9bef59a1a68033074`; MVP-Scope.md `f1c538ba405af71a29d0b015540ade64b2ed1b5db0055ca4fbcb34972043ca68`; Progress-Ledger-2026-12-25.md `d3483c857ae91f0d80f9c7917ed97af35fb31e5c7b1fd9cba74b929546436ce7` (the ledger hash is the version pushed in commit a9f046c9; this entry is being pushed as a separate ledger-only commit so the remote ledger carries it). **Explicit status: Phase 1 In Progress, awaiting ChatGPT review and user approval.** No gameplay decision was approved or changed in status by this revision.
- Files/outputs created or changed: this ledger updated (this entry); to be pushed as `Phase-1/Progress-Ledger-2026-12-25.md` in a separate ledger-only commit. No other document was altered.
- Decisions approved: None.
- Blockers/open questions: None. Mac ownership still unconfirmed (Phase 2 question).
- Status after session: Phase 0 — Completed; Phase 1 — In Progress, awaiting ChatGPT review and user approval.
- Next permitted action: Push this updated ledger as a separate commit; read the remote ledger back and verify its hash. Then wait for ChatGPT's final review and user approval. Do not mark Phase 1 Completed before that approval. No installation, development, or Phase 2 work authorised.

### 25 Dec 2026, 13:06 Asia/Dhaka — Phase 1 approved; Phase 2 authorised
- Phase: 1 → 2
- Work performed: The user approved the Phase 1 design baseline and explicitly authorised beginning Phase 2 (Technical Architecture), with the project principle DONE > PERFECT (record known imperfections and move forward; revisit them when implementation or testing demonstrates a correction is necessary). ChatGPT had verified the four Revision 3 findings as corrected and the ledger was synchronised (commit 00373a25). Phase 1 is therefore Completed. The five gameplay baselines remain PROPOSED — AWAITING USER APPROVAL — approving the design baseline did not approve them.
- Decisions approved: Phase 1 design baseline (documents, not the five baselines); Phase 2 authorised (architecture research and documentation only).
- Blockers/open questions: No Mac / Xcode / Apple Developer account — the one genuine architectural blocker, blocking Phases 10–11 only, not Phases 3–9.
- Status after session: Phase 0 — Completed; Phase 1 — Completed; Phase 2 — In Progress.
- Next permitted action: Produce the Phase 2 deliverables (Technical Architecture, Decision Records, Risks and Open Decisions), update this ledger, commit to GitHub under `Phase-2/`, and wait for ChatGPT review and user approval. No installation, download, game project creation, coding, or Phase 3 work authorised.

### 25 Dec 2026, 13:12 Asia/Dhaka — Phase 2 deliverables drafted
- Phase: 2
- Work performed: Drafted the three Phase 2 deliverables (documentation and research only; no installation, download, project creation, or coding). `Technical-Architecture-v1.0.md` (648 lines): executive summary and recommended stack; confirmed requirements and non-goals; engine/language comparison (Godot 4.7.x + GDScript recommended); client architecture; networking model (Nakama for accounts/matchmaking/storage + headless Godot dedicated server per match for authoritative simulation, ENet transport); server authority and proportionate anti-cheat; sessions/matchmaking/reconnect; server-side NPC simulation; backend/database (Nakama + PostgreSQL); hosting and costs (single Hetzner Singapore VPS, ~€5/month dev, ~€7–9/month + $99/year at first online version — all prices UNVERIFIED, verify at purchase time); iOS build/test/publish pipeline (export on Linux, build + sign on Codemagic free tier); performance and scalability (budgets, trigger-based scaling path); VM-suitable development workflow; traceability to GDD sections; known limitations. `Architecture-Decision-Records.md` (240 lines): ADR-01–ADR-13, all PROPOSED. `Architecture-Risks-and-Open-Decisions.md` (84 lines): risks R1–R12, one genuine blocker (no Mac/Xcode/Apple Developer account), open decisions AD-01–AD-12, future-fix backlog F-1–F-12 (non-critical GDD imperfections carried forward per DONE > PERFECT). Facts verified by web search 25 Dec 2026: Godot 4.7.2 latest stable (4.8 in beta); Nakama open source free, Heroic Cloud $600/month minimum; Codemagic free tier 250 macOS M2 minutes/month (cut from 500), $0.095/min beyond; Hetzner CX22-class ~€3.79–4.60/month + €0.50 IPv4, Singapore region since 2024; Photon free 20 CCU, Basic 200 CCU $8/month; Apple Developer Program $99/year. No Phase 1 gameplay decision was changed; the five baselines remain PROPOSED — AWAITING USER APPROVAL.
- Files/outputs created or changed: `workspace/pigeon-game/Technical-Architecture-v1.0.md`; `workspace/pigeon-game/Architecture-Decision-Records.md`; `workspace/pigeon-game/Architecture-Risks-and-Open-Decisions.md`; this ledger.
- Tests/evidence: Web sources checked 25 Dec 2026 and cited in the architecture document's Appendix A. No installation, download, coding, or Phase 3 work performed. No baseline presented as approved.
- Decisions approved: None in this session — all 13 ADRs and all architecture recommendations await user approval.
- Blockers/open questions: No Mac / Xcode / Apple Developer account (Risk R1, blocks Phases 10–11 only). Singapore latency from Dhaka unverified (Assumption AS-1, measure in Phase 6).
- Status after session: Phase 0 — Completed; Phase 1 — Completed; Phase 2 — In Progress (deliverables drafted, awaiting ChatGPT review and user approval).
- Next permitted action: Push the three Phase 2 documents plus this updated ledger to `emo412/pigeon-game-docs`, branch `main`, under `Phase-2/`, in one commit; verify the commit and read the uploaded files back by SHA-256. Then wait for ChatGPT's review and user approval. Do not mark Phase 2 Completed before that approval. Do not advance to Phase 3 without explicit approval.

### 25 Dec 2026, 13:32 Asia/Dhaka — Phase 2 ZIP reviewed; ChatGPT authorises the push; push verified
- Phase: 2
- Work performed: The user completed the ZIP review of the four Phase 2 files (`Pigeon_Game_Phase_2_Review.zip`, sha256 c4e9191e…) and ChatGPT authorises the GitHub push. **The push was already on GitHub: commit 0384a728c30388c967c3232fbf423bb2cc4a0f27** ("Phase 2: technical architecture, decision records, risks and open decisions", branch `main`, `Phase-2/`, 25 Dec 13:29 Asia/Dhaka). It executed when the user approved the push card, moments before the user's "do not push yet" message arrived — so no new commit was created for this authorisation: re-pushing identical content would have been a duplicate commit with no changes. **Verification (25 Dec 13:32, fresh):** the commit's file list was checked against the GitHub API — exactly four files changed, all added, all under `Phase-2/`: `Technical-Architecture-v1.0.md` (648 additions), `Architecture-Decision-Records.md` (240), `Architecture-Risks-and-Open-Decisions.md` (84), `Progress-Ledger-2026-12-25.md` (230); 1,202 additions, 0 deletions; parent 00373a25; no other file changed. All four files were read back from GitHub and verified against the local versions by SHA-256 — **all four MATCH**: Technical-Architecture-v1.0.md `0297d893d3b4d7a8397be8d383ecd0c38311aee3cd6a90534898ec385cd5157f`; Architecture-Decision-Records.md `3c5e0ba9e6552cb41876a8eb13dfb82d2f49b798cba42a1159655a8e294bd961`; Architecture-Risks-and-Open-Decisions.md `7f9a7c301399a86698e0e3cab8fb8f222b8bba7f1bc62fd15c4bb4322c467a0d`; Progress-Ledger-2026-12-25.md `6b039051e22a6e930704703bcaa0db77a25376fa491ef7e4392ed972590cfc05` (the ledger hash is the version pushed in commit 0384a728; this entry is being pushed as a separate ledger-only commit so the remote ledger carries it). **Three review observations remain future validation tasks, not reasons to delay the push** (per the user's DONE > PERFECT instruction). Their details were not specified in the authorisation message and are not recorded here — add them to this ledger when ChatGPT's review text is shared, and validate them in the phases they belong to. No architecture document was modified for this authorisation.
- Files/outputs created or changed: this ledger updated (this entry); to be pushed as `Phase-2/Progress-Ledger-2026-12-25.md` in a separate ledger-only commit. No other document was altered.
- Decisions approved: None in this session — ChatGPT authorises the push; Phase 2 itself remains In Progress until final review and user approval.
- Blockers/open questions: No Mac / Xcode / Apple Developer account (Risk R1, blocks Phases 10–11 only). Singapore latency from Dhaka unverified (Assumption AS-1, measure in Phase 6).
- Status after session: Phase 0 — Completed; Phase 1 — Completed; Phase 2 — In Progress (deliverables reviewed and on GitHub, awaiting final review and user approval).
- Next permitted action: Push this updated ledger as a separate commit; read the remote ledger back and verify its hash. Then wait for final review and user approval. Do not mark Phase 2 Completed before that approval. Do not advance to Phase 3 without explicit approval. No installation, download, game project creation, or coding authorised.
