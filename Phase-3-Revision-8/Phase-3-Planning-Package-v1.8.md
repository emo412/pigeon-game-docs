# Phase 3 — Greybox Prototype Planning Package

**Document:** `Phase-3-Greybox-Prototype-Planning-Package.md`
**Version:** v1.8 — Revision 8 (25 December 2026). Supersedes v1.7 (Revision 7, delivered 25 Dec 2026 18:47). See the Revision 8 correction report (`Pigeon_Game_Phase_3_Revision_8_Correction_Report.md`) for the 1 correction and the exact changed sections.
**Date:** 25 December 2026
**Phase:** Phase 3 — Greybox MVP prototype (planning only)
**Status:** **PROPOSAL — AWAITING USER APPROVAL.** Nothing in this document authorises implementation. Approval of this package permits only the agreed planning/documentation updates and kickoff (see §12). Phase 3 implementation requires a separate explicit approval after kickoff. No installation, download, repository creation, coding, or push happens before that implementation approval. Stage 3.1 begins only after it (§6, Stage 3.1 Entry).
**Companion document:** `Phase-3-Roadmap-Proposal.md` (the proposed roadmap update — also a proposal only)
**Sources (read for this package):** `Pigeon_Game_Master_Project_Plan_v1.md` v1.0 (Master Plan §5, Phase 3 definition); `GDD-v1.0.md` Revision 3 (commit a9f046c9); `MVP-Scope.md` Revision 3 (37-row inventory); `GDD-Open-Decisions.md` Revision 3 (OD-01–OD-27); `Technical-Architecture-v1.0.md` v1.3 (Revision 2.3, pushed 25 Dec 2026 as commit `6244053f`); `Architecture-Decision-Records.md` (ADR-01–ADR-13); `Architecture-Risks-and-Open-Decisions.md` (R1–R12, AD-01–AD-12, backlog F-1–F-13); `Progress-Ledger-2026-12-25.md` (Phase 2 Completed 25 Dec 2026).

**Labels used in this document:** **APPROVED** — decided in the Master Plan §3 or by the user. **PROPOSED — AWAITING USER APPROVAL** — every gameplay number and every recommendation in this package, unless marked APPROVED. **PROPOSED (architecture)** — a Phase 2 recommendation, approved as architecture when Phase 2 completed, still a proposal where it touches gameplay. No gameplay decision is approved by this package.

**Principle (user instruction, 25 Dec 2026): DONE > PERFECT.** This package plans the smallest prototype that proves the loop. Known imperfections are recorded and revisited when implementation or testing shows a correction is necessary — not polished now.

---

## 1. What Phase 3 is

### 1.1 The Master Plan definition (quoted)

Master Plan §5, Phase 3 — Greybox MVP prototype:

> **Purpose:** Prove the game loop with placeholder geometry and simple shapes.
>
> Build:
> - One small test environment.
> - Basic pigeon placeholder/player controller.
> - Third-person movement camera.
> - Aim/scope camera mode.
> - Basic target selection and elimination interaction.
> - A small number of NPC pigeon placeholders.
> - Basic correct-target and wrong-target scoring.
> - Minimal match start/end and debug UI.
>
> Initially prioritize a local/single-machine prototype if needed. Do not pretend it is online multiplayer until real network tests prove it.
>
> **Deliverable:** Runnable greybox prototype and a short capture showing the core loop.
>
> **Acceptance criteria:** A tester can move, switch camera mode, identify/target, eliminate, and see correct scoring/penalties. Critical bugs and limitations are documented. User approves.

### 1.2 The scope control

The MVP scope table is the scope control for Phases 3–6 (GDD §N.1):

> "**Scope rule:** if a feature is not in the table, it is not in the MVP. The MVP is the 'Essential' rows only."

And GDD §N.5:

> "**One map, one tool, one mode.** The MVP proves one thing: can strangers hide among pigeons, spot humans, and score fairly in 5:00…? Everything else is a distraction until that question is answered yes."

Phase 3 implements the **18 prototype rows** of that table (§3.1). Nothing else.

### 1.3 What "done" means for this package

This package is complete when the user has reviewed it and approved (or amended) it. Approval of this package does **not** approve any gameplay baseline, and does **not** authorise Phase 3 implementation — that needs a separate explicit approval, after which the work in §10 begins.

---

## 2. What Phase 3 takes from Phase 2

Phase 2 is Completed (Revision 2.3 pushed 25 Dec 2026, commit `6244053f`, all four files read back and SHA-256-verified). Phase 3 builds on it as follows. Every item below cites the architecture section it comes from.

### 2.1 Direct inputs — used in Phase 3

| # | Phase 2 item | What Phase 3 takes from it | Source |
|---|---|---|---|
| P3-01 | **Godot 4.8.x + GDScript** (ADR-01) | The engine and language. The exact patch is pinned at Phase 3 setup (check for a 4.8.1 maintenance release; fallback 4.7.2 if 4.8.x has an export regression). Never upgrade mid-phase. | Arch §2.2; AD-01 |
| P3-02 | **Mobile renderer + Compatibility fallback; ETC2/ASTC import on** (ADR-02) | The renderer settings for the project. No ray tracing, no heavy post-processing in the greybox. | Arch §2.3 |
| P3-03 | **Project layout** (§3.1) | The scene/script directory structure: `scenes/` (main, main_menu, match, pigeon_player, pigeon_npc, rooftop_row, hud, menus), `scripts/` (autoload, player, npc, net, ui, systems, server), `assets/`, `tests/`, `tools/`, `docs/`. Phase 3 creates this skeleton. | Arch §3.1 |
| P3-04 | **Autoloads** (§3.2) | `Game` (match state machine), `Settings`, `Audio` (placeholder tones only in Phase 3). `Network`, `Session`, and `MatchSim` (server-only) are **stubbed, not built** — their interfaces are respected so Phase 6 can fill them in, but no network code is written in Phase 3. | Arch §3.2 |
| P3-05 | **Client/server separation rule** (§3.2, §3.3) | No gameplay state lives in a UI node; UI reads state from `Game` and sends input only. In Phase 3 the "server" logic runs in-process on the same machine (local prototype), in the same code paths Phase 6 will run headless — so the separation is built now, the network is added later. | Arch §3.2, §3.3 |
| P3-06 | **Flight state machine** (§E.3 / §3.3, §5.2) | The 11-transition flight state machine, stamina (6 s) and recharge (4 s, full only) rules, and the validation list (speed caps, fire-state rules) are implemented as **local** rules in the prototype. Server-side validation of the same rules is Phase 6. | Arch §3.3, §5.1, §5.2; GDD §E.3 |
| P3-07 | **Greybox NPC subset** (§7.2) | Phase 3 uses the 5-state greybox NPC (Idle, Peck/Forage, Wander, Perch, Startled/Scatter on foot). The full 8-state machine is Phase 5. See §3.3 for the boundary. | Arch §7.2; GDD §G.2 |
| P3-08 | **Asset pipeline** (§3.4) | Blender → glTF `.glb`; CC0 textures only, one line per asset in `assets/ATTRIBUTION.md`; import settings (ETC2/ASTC on, texture caps). In Phase 3 this applies to placeholder geometry and the placeholder pigeon — no asset without a licence line ships. | Arch §3.4 |
| P3-09 | **Headless-first workflow + `tools/setup.sh`** (§12.1–§12.3, ADR-12) | The VM has no GPU/display: all Godot work there is headless. `tools/setup.sh` (written in Stage 3.1) must restore the toolchain from a bare VM: pinned Godot + matching export templates + Blender, with version checks and a recovery report. | Arch §12.1–§12.3 |
| P3-10 | **New private repo `pigeon-game`** (ADR-11) | Created in Stage 3.1 (not now). Game code, backend config (later), tools, CI. Docs stay in the public `pigeon-game-docs`. Never touch `emo412.github.io`. | Arch §12.2 |
| P3-11 | **Branching, review, definition of done** (§12.4) | `main` + short-lived `feature/<name>` branches; no direct commits to `main` for game code; every game-code change reviewed by the user and by ChatGPT against the GDD before merging; a phase is Completed only on evidence. | Arch §12.4 |
| P3-12 | **Testing on the VM** (§12.5, §10.5) | GDScript unit tests (headless) for pure logic; headless integration tests (boot the match scene, simulate inputs, assert state); no GUI testing on the VM — visual/feel testing happens on Masum's PC and (later) the iPhone. | Arch §12.5, §10.5 |
| P3-13 | **Cost: $0 in Phase 3** (§9.3) | No VPS is needed during development (Phases 3–5, $0). Nothing is bought in Phase 3. | Arch §9.3 |
| P3-14 | **Optional Linux iOS export check** (AS-3, ADR-09) | Running the iOS export once on the VM with the placeholder Team ID is **explicitly optional — not a Phase 3 gate, not an acceptance criterion, and not iOS pipeline validation**. The pipeline acceptance test runs on macOS (Codemagic) in Phase 10; the Linux export is not a substitute for it, and the pipeline does not depend on it. It may be skipped entirely. | Arch §1.3 AS-3, §10.3 |
| P3-15 | **Codemagic account + free-tier confirmation** (R9, F-10, AD-06) | In Stage 3.1: create the Codemagic account and confirm the free tier (250 macOS M2 minutes/month, verified 25 Dec 2026 — it was cut from 500 once before, so verify again at signup). Stage 3.1 records only that the account exists and the free tier is confirmed. **Phase 3 proves nothing about the iOS pipeline** — pipeline validation (unsigned Mac export, signed build, TestFlight) is a Phase 10 gate (see §6, Stage 3.1). | Arch §10.3; Risks R9, F-10 |
| P3-16 | **Performance budgets as design shape** (§11.1) | The budgets (60 fps, <150 draw calls, <300k triangles, <150 MB textures, <200 MB app) are **validated in Phase 10**, but the greybox is built to their shape from the start: low-poly, few materials, one shared pigeon mesh. No budget is an acceptance criterion in Phase 3. | Arch §11.1 |
| P3-17 | **Future-fix backlog items that touch Phase 3** (F-2) | Scope glint (0.5 s) vs scope-in (0.6 s): the glint ends 0.1 s before the scope is fully in. The glint itself is online-only (row 25) and is **not in the prototype**, so its feel cannot be verified in a Phase 3 playtest. When the glint lands in Phase 6, adjust the glint duration first, not the scope-in time. Recorded here so the tuning note is not lost. | Risks F-2 |

### 2.2 Deliberately NOT taken from Phase 2 in Phase 3

These are Phase 2 designs whose **implementation is a later phase**. Phase 3 must not build them, even though the architecture specifies them.

| Phase 2 design | Implementation phase | Why not Phase 3 |
|---|---|---|
| Nakama (accounts, matchmaking, storage, leaderboards) — ADR-03, §4, §6, §8 | Phase 6 | No network code is written in Phase 3 (GDD §N.2, "Phase scope"). The prototype is single-machine. |
| Headless dedicated match server + allocator — ADR-04, §4.4, §4.5 | Phase 6 | No match-server process, no allocator, no `POST /matches` in Phase 3. |
| ENet transport, snapshots (15 Hz), tick (30 Hz) — ADR-05, §4.2, §4.3 | Phase 6 | Single-machine prototype has no network; the 30 Hz tick / 15 Hz snapshot rates are proposals to validate in Phase 6 (AD-08). |
| Match tokens (Nakama sole issuer, HS256, `kid`, revocation) — §5.2 | Phase 6 | No tokens, no key files, no revocation list in Phase 3. |
| Server-authoritative validation, lag compensation (350 ms cap), results + ACK flow — §5.2, §4.5 | Phase 6 | The same rules run **locally** in Phase 3; server authority and lag compensation are Phase 6. |
| PostgreSQL + migrations + backups — ADR-07, §8 | Phase 6 | No database in Phase 3. Scores live in memory for the match only. |
| VPS (DigitalOcean Singapore $24/month) — ADR-08, §9 | Phase 6 | $0 in Phase 3. Nothing is ordered. |
| iOS pipeline end-to-end (Codemagic Mac job, signing, TestFlight) — ADR-09, §10.3 | Phase 10 (first device build) | Phase 3 proves nothing about the iOS pipeline. Stage 3.1 records only the Codemagic account and configuration (see §6). Pipeline validation is Phase 10. No Apple Developer account is created in Phase 3 (AD-11: create it when TestFlight is near). |
| Device-ID auth — ADR-10, §6.1 | Phase 6 | No accounts in the prototype. |
| Anti-cheat beyond server validation — ADR-13, §5.3 | Phase 6 (server validation); post-MVP (DTLS) | No anti-cheat in Phase 3; the ENet encryption question (F-13) is post-MVP. |

### 2.3 What Phase 2 left undecided that Phase 3 must work around

- **The five gameplay baselines are still PROPOSED — AWAITING USER APPROVAL** (4–8 players, 5:00 matches, +100/−50, Seedshot). Phase 3 implements them as the **frozen test baseline** (§3.2): the numbers used for building and testing, changeable only by an explicit user decision recorded as a scope change. Approving this package does not approve the baselines.
- **The exact Godot patch version** (AD-01) is pinned at Phase 3 setup, not now.
- **The bundle ID** (AD-02, `me.masum-emo.pigeon` PROPOSED) is needed for the export preset in Stage 3.1; it is not registered anywhere until the user approves it.
- **The working title** (OD-01, "Coovert Ops" recommended) is not needed for Phase 3 and can change later without re-registering anything.
- **The minimum iPhone model** (AD-05) is undecided; Phase 3 does not need it (device testing is Phase 10).

---

## 3. Scope — the 18 prototype rows

### 3.1 The scope table (GDD §N.2 / MVP-Scope.md, rows 1–18)

These 18 rows are the whole of Phase 3. Each row states what Phase 3 implements and what it explicitly leaves out. All values are **PROPOSED — AWAITING USER APPROVAL** unless marked APPROVED.

| # | Feature (MVP-Scope row) | Phase 3 implements | Phase 3 explicitly leaves out |
|---|---|---|---|
| 1 | Third-person pigeon movement | Walk 2.2 m/s, scurry 3.8 m/s at full joystick deflection; left virtual joystick; acceleration 0.4 s, deceleration 0.4 s ground / 0.6 s air; turn 180°/s ground, 120°/s air; capsule collision, slide along walls, soft pigeon–pigeon push, no fall damage | Touch-feel tuning on a real device (Phase 10) |
| 2 | First-person/scope aiming (2.5x) | Hold Aim, drag to look; movement capped at 1.0 m/s while scoped; scope-in 0.6 s, re-entry delay 0.3 s, look sensitivity 50% while scoped | Scope glint (online row 25) |
| 3 | Flight | Takeoff via Fly button after 1 s run-up (or instant from perch); hold-to-fly, release-to-glide/land; 7 m/s, 6 s stamina, 4 s full-only recharge; glide decays toward ~4 m/s; automatic landing (0.5 s recovery, cannot shoot); out-of-bounds auto-glide (max 3 s, no shooting); the 11-transition flight state machine (§E.3) | Nothing — flight is a Phase 3 system in full (local rules) |
| 4 | Perching | 12+ perch points; perch state with look-around (camera orbits freely while the pigeon stays put) | Finished perch animation (Phase 4) |
| 5 | Peck interaction near seed piles | Context Peck button within 1.5 m of a seed pile; tap = one peck (~0.5 s); repeated taps chain into a 2–6 s / 3–8-peck bout; no points, no cooldown | Finished peck animation (Phase 4); Drink uses a placeholder pose (finished Drink is Phase 4) |
| 6 | Correct elimination +100 | Eliminating a human-controlled pigeon: +100, score shown top-centre | Streak bonus (online row 20) |
| 7 | Wrong NPC elimination −50 | Eliminating an NPC: −50; score shown top-centre; score can go negative (no floor). **No streak exists in the prototype, so there is no streak to reset** — the online streak-reset rule (OD-06) applies only in Phase 6, with the streak bonus (online row 20). | Nothing — the penalty is a Phase 3 rule |
| 8 | Match timer 5:00; first to 300 or highest at timer; tie-break | 5:00 timer; win at first to 300 or highest at timer; tie-break in order: most correct → fewest wrong → earliest last correct; shared win if still tied; no sudden death, no overtime | The lobby that starts the match (online row 26); the results screen (online row 30) — the match end is shown in the minimal match-end UI (§3.1, Master Plan) |
| 9 | Respawn (5 s) + spawn grace (3 s) | Respawn 5 s after elimination at a random spawn point (excluding the point just died at); 3 s grace — cannot be eliminated, cannot eliminate; grace invisible to others (no shield/glow/icon); the spawning player sees a "Grace 3…2…1" indicator; a shot at a graced bird resolves as a miss with no distinguishing feedback; death-cam 5 s, direction only, no shooter name | Permanent elimination (not in the MVP) |
| 10 | NPC pigeons — greybox behaviour | 5 states only: Idle, Peck/Forage, Wander, Perch, Startled/Scatter on foot. See §3.3 for the boundary. Prototype may start with fewer NPCs and scale up | The full 8-state AI, Flee, Takeoff/Fly, Land, personality seeds, ±20% jitter, the 10-second test (all Phase 5) |
| 11 | NPC flocking | Drift to seed pile / flock centre, 0.5–1.5 m spacing; typically 4–12 pigeons per pile | NPC counts 24/30/36 + replacement (online row 22) — the prototype uses a smaller, scalable count (see §3.3) |
| 12 | NPC reactions | Scatter on elimination (10 m radius, 3 s); alarm coo. Scatter triggers: sprint within 2 m, or a shot fired within 15 m | NPC flights between areas (Phase 5) |
| 13 | MVP map "Rooftop Row" | 70 m × 50 m; 3 rooftops at different heights (Roof A 6 m, Roof B 9 m, Roof C 12 m above street) + street level; 8 spawn points (3 street / 2 Roof A / 2 Roof B / 1 Roof C); 4 seed-pile flock zones; 3 water points; 12+ perch points; greybox geometry first (boxes + primitives) | Finished map art, props, and readability pass (Phase 7) |
| 14 | Sightline rule + cover + boundaries | No unobstructed sightline over 30.0 m found in the sampled set (AC-2 sampled verification — not proof of every sightline; matches Seedshot range); hard cover every 8–10 m along the four sampled routes R1–R4 (AC-2 verifies these four only, not every possible movement route; cover ≥0.5 m above walking surface); invisible walls + parapets (1.0 m high); falling off triggers auto-glide back; no fall damage in MVP | Finished boundary visuals (Phase 7) |
| 15 | Touch controls | Control scheme: joystick, camera drag, Aim, Seedshot button, Fly button, Peck/Drink context buttons, Pause button. Implemented once as Godot input actions; tested in Phase 3 with keyboard/mouse on PC (same actions); the on-screen touch layout is present as placeholder UI. **No LISTEN button in the prototype.** | Touch-feel tuning on a real device (Phase 10); Listen (online row 24) |
| 16 | HUD | Score top-centre, timer top-right, cooldown radial near Aim; **no minimap, no elimination feed, no streak indicator** (no streak exists in the prototype, so no streak UI of any kind is shown) | Streak bonus + indicator (online row 20, Phase 6); results screen (online row 30); full settings (online row 31 — prototype may have a subset) |
| 17 | Main menu + How to Play (3 screens) | Minimal menu and 3 tutorial screens | Finished menu art (later phases) |
| 18 | Pigeon model + 12 placeholder animation states | Placeholder pigeon (primitive geometry) with 12 placeholder states: Idle, Walk, Scurry, Turn, Peck, Takeoff, Flap, Glide, Land, Perch idle, Hit, Eliminated. Drink, Scatter, Scope/Aim, Rest use simple placeholder poses, not finished clips | The finished pigeon model and the 4 further states (Phase 4) |

### 3.2 The frozen test baseline (all PROPOSED — AWAITING USER APPROVAL)

Phase 3 builds and tests against these numbers. They are the GDD's canonical proposed values, frozen for the prototype at kickoff. **Approving this package does not approve them.** If the user changes any of them, the change is recorded as a scope change and the affected stage is re-tested.

| Area | Value | Source |
|---|---|---|
| Human players (prototype) | 1 human + NPC placeholders (4–8 humans is the online target, row 21) | MVP-Scope row 21 note; GDD §C.1 |
| NPC placeholders (prototype) | Start small (see §3.3), scale up toward 24/30/36 as the greybox allows | MVP-Scope row 10 note; GDD §G.2 |
| Match | 15 s spawn/intro (movement and looking allowed, no elimination, timer not running); 5:00 timer; first to 300 or highest at timer | GDD §C.2–§C.5 |
| Scoring | Correct human +100; wrong NPC −50; miss 0; being eliminated 0; no assist scoring in MVP; no score floor; **no streak, no streak counter, no streak reset** — the streak bonus (+25 per consecutive correct beyond the first) is online-only (row 20, Phase 6). In the prototype the win threshold is a score, not a count: score = 100 × correct − 50 × wrong, and the match ends as soon as a score reaches 300. Three correct eliminations reach 300 only with zero wrong eliminations (3 × 100 − 0 = 300); each wrong elimination costs 50, so one wrong means a fourth correct is needed (4 × 100 − 50 = 350), two wrongs also need a fourth (4 × 100 − 100 = 300), and three wrongs need a fifth (5 × 100 − 150 = 350). The minimum to win is three correct eliminations — with no wrongs. | GDD §B.3, §H.1 |
| Streak | **Not in the prototype** (online row 20: +25 per consecutive correct beyond the first) | MVP-Scope row 20 |
| Seedshot (placeholder shot) | 1 shot per 8 s local cooldown; range 30 m; scope 2.5x; scope-in 0.6 s; hipfire spread 8°, scoped spread 1.5°; sway steadies after 1 s still; no ammo limit; no firing while flying / gliding / scurrying; re-entry delay 0.3 s | GDD §F.2 |
| Movement | Walk 2.2 m/s; scurry 3.8 m/s; flight 7 m/s; stamina 6 s; recharge 4 s (full only, timer restarts on early takeoff); takeoff 1 s run-up or instant from perch; glide decays toward ~4 m/s | GDD §E.2–§E.3 |
| Respawn | 5 s; random spawn (excluding death point); 3 s grace, invisible to others | GDD §B.4, §C.4, §F.6 |
| Camera | **APPROVED (Master Plan §3):** third-person during normal movement; first-person/scope while aiming. Numbers PROPOSED: zoom 2.5x, scope-in 0.6 s, scoped movement 1.0 m/s, look sensitivity 50% while scoped | GDD §A.2, §F.2.4, §J.5 |
| Map | Rooftop Row 70 m × 50 m; roofs 6/9/12 m; 8 spawns; 4 seed piles; 12+ perches; 3 water points; no unobstructed sightline over 30.0 m found in the sampled set (AC-2 sampled verification, not proof of every sightline); cover every 8–10 m along the four sampled routes R1–R4; density cap 14 pigeons in any 5 m-radius circle; at least 2 NPCs at each pile (via replacement — online) | GDD §I.1–§I.9 |
| Working title | "Coovert Ops" (recommended; alternatives: Pigeon Protocol, Flock & Dagger, Undercover Coo, Rooftop Rooks) — PROPOSED, not needed for Phase 3 | GDD OD-01 |

**Open point flagged for kickoff (not a blocker):** GDD row 19 says the prototype "tests aiming with a placeholder shot" while the online version needs "the real tool, cooldown, and range". This package proposes the placeholder shot **with** the local rules (8 s cooldown, 30 m range, spreads) implemented as tunable constants in the single-machine prototype, so the feel of the tool can be tested now and the same constants become the server-validated rules in Phase 6. If the user prefers a pure placeholder shot with no cooldown/range enforced, that is a one-line scope change at kickoff — it does not change the stages.

### 3.3 The NPC boundary — greybox placeholders (Phase 3) vs NPC AI (Phase 5)

This is the boundary the user asked to be kept sharp. The designated phase for the NPC system is **Phase 5** (Master Plan §5; GDD §G.2; arch §7.2).

**Phase 3 NPC placeholders — what they are:**
- A small number of pigeons with **only five states**: Idle, Peck/Forage, Wander, Perch, Startled/Scatter on foot (GDD §G.2, quoted): *"The Phase 3 greybox prototype uses a placeholder NPC with only five states — Idle, Peck/Forage, Wander, Perch, and Startled/Scatter (a hop on foot) — enough for humans to hide among and for the loop to be tested."*
- Simple scripted behaviour: drift to a seed pile / flock centre (0.5–1.5 m spacing, 4–12 per pile), timed state changes (peck bout 2–6 s / 3–8 pecks; idle pause 1–4 s; wander leg 3–8 s; perch stay 8–20 s), scatter on elimination (10 m, 3 s) and alarm coo.
- They run **locally, in-process, on the same machine** — no server, no synchronisation, no network.
- Count: start small (e.g. 8–12 placeholders) and scale up toward the 24/30/36 targets as the greybox allows (MVP-Scope row 10 note). The exact starting count is a Stage 3.5 tuning choice, recorded when chosen.

**Phase 3 NPC placeholders — what they are NOT:**
- Not AI: no Flee state, no Takeoff/Fly, no Land, no navigation or obstacle avoidance, no reactions to sounds/threats beyond the scripted scatter triggers, no behaviour variation.
- No personality seeds, no ±20% timer jitter, no deliberate imperfections (all Phase 5, GDD §G.7).
- No NPC replacement: an eliminated placeholder is **not** replaced after ~10 s in the prototype (replacement is online row 22 / GDD §G.8, Phase 5). The flock depletes across a prototype match — recorded as a known limitation (§5, AC-8 note).
- No 10-second believability test: that test is the **Phase 5 gate** (GDD §G.7), run against the greybox NPCs in Phase 5. It is not a Phase 3 criterion.
- Not visually distinguishable from the human pigeon: by design, all pigeons look identical at a glance (GDD §D.1, §K.1); differences are behavioural, not visual. Humans never coo; only NPCs coo — so a cooing bird is an NPC, but silence proves nothing (GDD §D.6, §K.3).

**Phase 5 (for reference only — not planned here):** the full 8-state machine (adding Flee, Takeoff/Fly, Land), personality seeds, ±20% jitter, behaviour variation, replacement, navigation, difficulty tuning, server-side simulation, and the 10-second test as its gate.

### 3.4 How a player identifies a human-controlled pigeon in the prototype (PROPOSED — AWAITING USER APPROVAL)

No name tags, no coloured outlines, and no icons appear over any pigeon (OD-21, proposed; AC-10 verifies their absence). There is no LISTEN button and no scope glint in the prototype (both online-only, Phase 6). Identification in the prototype is therefore by **observed behaviour alone** — what a pigeon does, including the sounds its behaviour produces (an NPC coo is tell I-6, not an added cue). This section defines the observable tells the prototype is built to support. It is a Phase 3 working definition derived from the GDD's existing behaviour rules — it does not approve OD-21, OD-12, or OD-23, and it adds no new mechanic.

**Observable tells (all derived from rules already in the GDD):**

| # | Tell | Why it identifies a human | GDD source |
|---|---|---|---|
| I-1 | **Flight / takeoff.** A pigeon that takes off and flies is human-controlled. | NPC placeholders have no Takeoff/Fly state (§3.3); only the human pigeon flies. | §E.3, §G.2 |
| I-2 | **Scurry.** A pigeon moving at scurry speed (3.8 m/s) in a sustained, directed run is human-controlled. | NPC placeholders move only at their scripted Wander pace; they never scurry. | §E.2, §G.2 |
| I-3 | **Deliberate perching.** A pigeon that perches, looks around, and changes perch by choice (rather than on a timer) is human-controlled. | NPC perches are timed stays (8–20 s) with no look-around choice. | §E, §G.2 |
| I-4 | **Aiming posture.** A pigeon that stops, aims (scope posture, movement capped at 1.0 m/s while scoped), and tracks another bird is human-controlled. | NPC placeholders never aim. | §F.2 |
| I-5 | **Reaction to the observer.** A pigeon that changes its movement in response to being approached or watched (other than the two scripted scatter triggers) is human-controlled. | NPC placeholders react only via the scripted scatter triggers (sprint within 2 m, shot within 15 m). | §G.2 |
| I-6 | **Cooing.** A cooing bird is an NPC. | Humans never coo; only NPCs coo — but silence proves nothing, since most NPCs are silent most of the time. The coo is the NPC's own behaviour, not a marker added for the player; it is the only sound that distinguishes an NPC from a human. | §D.6, §K.3 |
| I-7 | **Pecking pattern (weak tell).** A pigeon that starts and stops pecking irregularly, in response to what is around it, is human-controlled; NPC pecking runs its timed bout (2–6 s / 3–8 pecks) to completion. | NPC pecking is on a timer, not chosen. The strong tells are I-1, I-2, and I-4; I-7 alone proves little. | §E, §G.2 |

**What identification is NOT in the prototype:** no label, outline, icon, colour, added sound cue, or UI element distinguishes a human pigeon from an NPC placeholder. The one audible difference is NPC behaviour itself, not an aid added for the player: NPC placeholders coo (tell I-6) — a cooing bird is an NPC — while the human pigeon never coos; but silence proves nothing, since most NPCs are silent most of the time. No other sound distinguishes humans from NPCs: there are no footstep, wingbeat, or voice differences, and no sound radar or audio marker exists in the prototype. The second-human test fixture (§5, AC-7) is visible only to the test harness, never rendered, and disabled in the normal prototype build. Any identification aid that appears in a playtest build is a bug, not a feature.

**Test:** the behavioural identification test (AC-15) verifies that a tester can identify the randomised scripted fixture by these tells alone, with no aids enabled — it does not prove identification of a real human-controlled pigeon (see AC-15's recorded limitation).

---

## 4. Objectives

Phase 3 succeeds when all of these are true. Each objective is verified by the acceptance criteria in §5.

| # | Objective | Verifies |
|---|---|---|
| O-1 | A tester can move a placeholder pigeon through Rooftop Row (walk, scurry, fly, glide, perch, peck) with the proposed numbers, on one machine, with no network. | AC-3, AC-4, AC-11 |
| O-2 | A tester can switch between third-person movement and first-person/scope aiming, and the switch feels correct (timings, speeds, sensitivity). | AC-5, AC-11 |
| O-3 | A tester can aim, fire the placeholder Seedshot, hit or miss, and see the correct score change (+100 / −50 / 0) immediately. | AC-6, AC-7, AC-11 |
| O-4 | A tester can play a complete local match: intro → 5:00 timer → win/tie-break → match end, with respawns and grace working. | AC-9, AC-11 |
| O-5 | The greybox NPC placeholders are present in numbers that make hiding possible, and behave only within the five states — nothing in the prototype pretends to be NPC AI. | AC-8 |
| O-6 | The project is set up so Phase 4–6 can build on it without rework: pinned engine, repo, setup script, client/server separation, unit + headless integration tests running. | AC-1, AC-12 |
| O-7 | Every limitation of the prototype is written down (not discovered later by surprise), and the capture video shows the real loop, not a staged ideal. | AC-13, AC-14 |
| O-8 | A tester can identify the randomised scripted fixture (stand-in for a human-controlled pigeon) by behaviour alone — using the tells in §3.4 — with no name tags, outlines, icons, or other identification aids. (AC-15's limitation: this does not prove real-human identification — see AC-15.) | AC-15 |

---

## 5. Acceptance criteria (measurable)

Each criterion states **what** is checked, **how** it is checked, and **what counts as passing**. Verification is by evidence (test log, measurement, screenshot/clip), not by claim — Master Plan §1, §6. There are fifteen criteria (AC-1–AC-15). Phase 3 is Completed only when all fifteen pass **and** the user approves.

| # | Criterion | How it is verified | Pass |
|---|---|---|---|
| AC-1 | **Project boots.** The Godot project opens and the match scene boots headless on the VM (`godot --headless`) and in the editor on Masum's PC, from a fresh clone of the private repo after running `tools/setup.sh`. | Headless boot log on the VM; editor screenshot on the PC. | Both boot with no errors; the pinned Godot version is the one in the repo notes. |
| AC-2 | **Rooftop Row matches the spec.** 70 m × 50 m footprint; roofs at 6/9/12 m; 8 spawn points (3 street / 2 Roof A / 2 Roof B / 1 Roof C); 4 seed piles; 12+ perch points; 3 water points; no unobstructed sightline over 30.0 m found in the sampled set (AC-2 is sampled verification, not proof of every sightline); hard cover every 8–10 m along the four sampled routes R1–R4 (AC-2 verifies these four only); parapets 1.0 m; invisible walls; falling off triggers auto-glide back. | A headless measurement script (Stage 3.2 work) samples the map and writes a measurement table to the test log: (a) sightlines — a 5 m grid over the 70 m × 50 m footprint (15 × 11 = 165 sample points at 1.5 m eye height above the local surface), from each point a ray to every spawn point (8) and every perch point (12+), recording every unobstructed ray longer than 30.0 m; PLUS a second sweep with the same grid offset by 2.5 m in x and y (14 × 10 = 140 sample points; 305 points total), which improves sampling coverage: a sightline corridor narrower than 5 m that falls between the first grid's points may be caught by the second — but this is not guaranteed. Both sweeps can still miss sightlines: a corridor that falls between the sample points of both grids is not detected, because this is sampled verification, not exhaustive proof. **This is sampled verification, not proof:** it establishes that no unobstructed ray over 30.0 m exists in the sampled set; it does not prove that no sightline over 30.0 m exists anywhere on the map. **Known limitation of this sampling (stated, not hidden):** the grid samples only at 1.5 m eye height above the local surface and only rays to spawn/perch points — a sightline visible from a perch, from flight height, or to a mid-roof position is not sampled, and a corridor narrower than 2.5 m could still fall between points of both sweeps. The residual risk is bounded by the offset sweep, by the cover-gap measurement below, and by the Stage 3.7 playtest (a tester who finds a dominating sightline logs it as a bug under AC-14). Unsampled sightlines remain unverified; they are a recorded prototype limitation (AC-14) and a future validation item for Phase 7 map work. (b) cover spacing — along four defined routes, each a fixed polyline in map coordinates (origin at the south-west corner of the 70 m × 50 m footprint, x east 0–70 m, y north 0–50 m; heights are metres above street level): R1 street centreline (0, 25) → (70, 25) at ground level; R2 Roof A centreline (4, 14) → (24, 14) at 6 m; R3 Roof B centreline (27, 14) → (47, 14) at 9 m; R4 Roof C centreline (50, 14) → (66, 14) at 12 m. The roof footprints that contain these routes are part of the test baseline (PROPOSED): Roof A x 4–24 m, y 6–22 m; Roof B x 27–47 m, y 6–22 m; Roof C x 50–66 m, y 6–22 m — the 3 m gaps between roofs are the plank bridge A–B (x 24–27) and the pipe crossing B–C (x 47–50). Cover is measured as follows, so the result is reproducible from the measurement table alone. A **hard-cover element** for this measurement is any solid map element at least 0.5 m above the walking surface whose footprint intersects the 2 m-wide corridor centred on the route centreline (1 m either side). **Exact geometry is the required method for certifying a route's cover-gap pass:** for each element, the script calculates the intersection of the element's geometric footprint with the 2 m corridor as a set of disjoint continuous segments — the along-route ranges over which the corridor intersects the footprint — by analytic intersection of the footprint (its plan polygon and height, as built in the editor) with the route centreline. A non-convex or irregular footprint may intersect the corridor in more than one disconnected segment; each continuous segment is recorded as its own interval. An element's intersection is never collapsed to a single [first start, last end] span: the uncovered stretch between two disconnected segments of the same element is a gap, not cover. Each recorded interval is the true interval of its segment, not a sampled approximation, and no measurement tolerance applies to it. The gap is computed from the geometry as built, not from the specification coordinates; the ±0.5 m placement check in the pass column is a separate check that the built map matches the specification. **Sampling fallback (only if exact geometry is impractical):** if an element's footprint cannot be expressed exactly (for example freeform or organic geometry with no exact plan polygon), the script may instead walk the route at 0.25 m intervals and record, for every distinct hard-cover element, the samples at which the element is present. Sampled presence proves cover at the sampled point only — it does not prove continuous cover between two samples. Every span between adjacent samples is treated as unverified unless continuous cover across that span is independently established. An unverified span is never merged into a covered interval merely because both endpoint samples report the element as present: a run of consecutive present samples is not a covered interval, and the stretch between its first and last sample is not certified cover. Continuity across a span is independently established only when (a) the exact-geometry method computes it, or (b) the element's footprint is documented in the measurement table as a convex primitive (its type recorded — for example a box, cylinder, or sphere) and both endpoint samples report that element present: a convex footprint intersecting the corridor at both endpoints intersects it at every position between them, so the span is covered. A freeform or organic mesh's convexity must never be assumed. If continuity cannot be established for a span, that span is treated as a gap, not cover. The fallback therefore returns UNVERIFIED — treated as FAIL for certification — whenever a span the pass would rely on is unverified: it does not certify a pass, and the stage must then use exact geometry or revise the map. The v1.6 claim that a recorded gap overestimates the true gap by less than 0.5 m is withdrawn: it rested on a recorded run being a subset of a single true segment, which the test case below refutes. No error bound on gaps is claimed for sampled runs. For certified intervals (continuity independently established), the interval is a subset of the true segment. Gaps between certified intervals carry no less-than-0.5 m error bound: an unverified span lying between two certified intervals may contain undetected cover sections — a narrow section of a freeform or organic element, entirely between adjacent samples, with no sample landing on it — and such sections split a large measured gap into several much smaller physical gaps, so the measured gap can overestimate the actual maximum physical gap by more than 0.5 m. No finite error bound is claimed for fallback-computed physical gaps. Treating unverified spans as gaps cannot underestimate the maximum physical uncovered gap — every true gap lies inside a measured gap — but it may overestimate it without a proven finite bound. **Second test case (the fallback must pass this test):** a measured gap of 9.00 m between two certified intervals — the first ending at 10.00 m, the second starting at 19.00 m — with three small cover sections hidden inside it, each entirely between adjacent 0.25 m samples: [12.05, 12.20], [14.30, 14.45], and [16.55, 16.70], each 0.15 m wide, with no sample landing on any of them. The true gaps are then 2.05 m, 2.10 m, 2.10 m, and 2.30 m, so the true maximum physical gap is 2.30 m — the measured gap of 9.00 m overestimates it by 6.70 m, far more than 0.5 m. The fallback must report the measured gap as 9.00 m, must not claim that the true maximum physical gap is within 0.5 m of 9.00 m, and must not certify the route as passing on the basis of the measured gap alone: the spans inside the measured gap are unverified, so it returns UNVERIFIED (FAIL for certification) and the stage must use exact geometry or revise the map. **Test case (the fallback must pass this test):** two cover segments separated by a 0.10 m uncovered gap positioned entirely between adjacent 0.25 m samples — for example samples at 10.00 m and 10.25 m both present, with the uncovered gap [10.05, 10.15] between them. The fallback must record two present samples; it must not report a continuous covered interval spanning [10.00, 10.25]; it must return UNVERIFIED (FAIL for certification); it must not certify the route as passing. Exact geometry on the same configuration records two segments and the 0.10 m gap. All recorded intervals from all elements — every exact-geometry segment and every certified fallback span — are collected into one set for the route. **Merge rule:** sort the intervals by start position; walk them in order, merging an interval into the current covered interval whenever it touches or overlaps it (its start is less than or equal to the current covered interval's end), extending the end to the larger of the two ends; otherwise it starts a new covered interval. Intervals are merged only when they truly touch or overlap — a positive separation is never merged away. An unverified span is never part of a covered interval: it is a gap, not cover. A **gap** is a physical distance along the route with no hard cover: the distance between two consecutive merged covered intervals (next merged interval's start − previous merged interval's end), plus the gap from the route start to the first merged interval's start position and the gap from the last merged interval's end position to the route end. If a route has no covered interval at all, the single gap is the whole route length. The **maximum physical gap** for the route is the largest of these gaps. The measurement table records, per route, the method used (exact geometry, or the sampling fallback with its 0.25 m step and, for each span, whether its continuity is independently established and how), every recorded interval (start and end position, with the element and the segment or certified span it belongs to), every present sample the fallback recorded, and every calculated gap — not just the maximum. **Reproduction:** a reviewer takes the table's intervals, sorts them by start, applies the merge rule above (merge only where the next start is less than or equal to the current end), recomputes each gap as (next merged interval's start − previous merged interval's end), including (first merged interval's start − 0) and (route length − last merged interval's end), takes the largest, and compares it with the table's stated maximum — the two must agree exactly for the exact-geometry method, and must agree with the table's recorded gaps for the fallback. The reviewer also checks that no interval in the table is a sampled run: any interval whose endpoints are merely the first and last present samples of a run, with an unverified span between them, is not a certified interval, and the measurement fails. If any recomputed gap differs from the table, or any gap is missing, or any table interval spans an uncovered stretch (a first-to-last span across an absent region or across two disconnected segments), the measurement fails. Dimensions (footprint, roof heights, parapets) measured in-editor by coordinates. A top-down screenshot with dimensions is filed as an illustration only — it is not evidence. | Every listed element present and measured within ±0.5 m; zero unobstructed sightline rays over 30.0 m found in the sampled set (both sweeps, 305 points; ray lengths recorded to 0.1 m; placement tolerance ±0.2 m) — this is sampled verification only, not proof that no sightline over 30.0 m exists anywhere on the map; maximum physical cover gap ≤ 10.0 m on each of the four sampled routes R1–R4 — no tolerance is added to the 10.0 m threshold: for the exact-geometry method the computed gap is the true gap; the sampling fallback does not certify a pass — it returns UNVERIFIED (treated as FAIL) unless continuity is independently established for every span the pass relies on (see verification (b)); a recorded gap over 10.0 m fails, even by 0.1 m — this verifies the four sampled routes only, not every possible movement route; all four routes present at their stated coordinates (±0.5 m). |
| AC-3 | **Movement numbers hold.** Walk 2.2 m/s, scurry 3.8 m/s, flight 7 m/s, stamina 6 s, recharge 4 s full-only (timer restarts on early takeoff), takeoff 1 s run-up / instant from perch, glide decays toward ~4 m/s, landing 0.5 s recovery (cannot shoot), no fall damage. | Timed runs over marked distances in the greybox (e.g. 22 m walk in ~10 s); stamina timed with a stopwatch; a measurement table in the test log. | Each measured value within ±5% of the proposed number (or ±0.2 m/s, whichever is larger). |
| AC-4 | **Flight state machine.** All 11 transitions of GDD §E.3 behave as specified, including: scoped pigeons cannot take off; Fly does nothing with empty stamina; releasing Fly enters glide; landing is automatic in range. | A transition checklist, each transition exercised in the editor and ticked with the observed result. | All 11 transitions behave as specified; any deviation is logged as a bug, not silently accepted. |
| AC-5 | **Cameras.** Third-person while moving; scope 2.5x with 0.6 s scope-in (cannot fire during it), 0.3 s re-entry delay, movement 1.0 m/s while scoped, look sensitivity 50% while scoped; no black flash, no disorientation; perched camera orbits freely. | In-editor test + recorded clip showing the switch both ways. | Timings measured within ±0.1 s; zoom and sensitivity as specified; no visual glitch in the clip. |
| AC-6 | **Placeholder Seedshot.** Fire works on ground/perched at walk speed or slower; 8 s local cooldown enforced (starts on firing, hit or miss); range 30.0 m (raycast clamped at 30.0 m from the muzzle); hipfire spread 8°, scoped spread 1.5°; no firing while flying, gliding, scurrying, scoped-in (0.6 s), or in spawn grace; no ammo limit. | Reproducible Seedshot fixture (Stage 3.6 work): a fixed firing position (coordinates recorded in the test log) and three stationary fixture pigeons placed at exactly 29.0 m, 30.0 m, and 31.0 m from the firing position, measured origin-to-origin (firing pigeon origin to target pigeon origin), placement tolerance ±0.1 m. The pellet is a raycast clamped to 30.0 m from the muzzle; the hit test is against the target's collision capsule (the same capsule as the player pigeon). Three repeated trials at each distance, plus a near-range check at 10 m. Cooldown timed; state-blocked firing attempted in each blocked state. | Hit registered on the capsule at 29.0 m and at 30.0 m in all three trials each; no hit registered at 31.0 m in any trial; hit at 10 m; cooldown 8 s ±0.5 s; every blocked state refuses to fire. |
| AC-7 | **Scoring and respawn.** Correct human +100; wrong NPC −50; miss 0; being eliminated 0; **no streak, no streak counter, no streak indicator, no streak reset**; score can go negative; respawn 5 s at a random spawn (excluding death point); 3 s grace invisible to others (shot at a graced bird = miss, no distinguishing feedback); death-cam 5 s, direction only. | Scripted playtest using the second-human test fixture (test-only, defined below): the tester eliminates the fixture pigeon (flagged human-controlled in the test harness) and the HUD score must change by exactly +100; the tester eliminates an NPC placeholder and the score must change by exactly −50; one miss (0); one elimination of the tester (0). Score read from the HUD after each event. Respawn timed; grace tested by shooting a graced bird. **Second-human test fixture:** a scripted pigeon entity flagged in the test harness as human-controlled, spawned by the headless integration test and by a debug command in the editor build only. It is driven by a recorded input script through the same player-controller code path as the human tester (walk/scurry/fly/perch), so it exhibits the identification tells I-1–I-5 and I-7 (§3.4) exactly as a second human would. Its human flag is visible ONLY to the test harness (assertions and the test log); it is never rendered, never shown in the HUD, and never sent to any other system. The fixture is disabled in the normal prototype build (test-only build flag) and cannot appear in the acceptance playthrough. The fixture's identity is revealed to the tester only after the shot, from the test log. | Every score change exactly as specified (+100 on the fixture pigeon, −50 on the NPC, 0 on a miss and on being eliminated); no streak state exists anywhere in the scoring code (verified by code inspection — no streak counter, no streak indicator, no streak reset); respawn 5 s ±0.5 s; grace behaves as specified. |
| AC-8 | **NPC placeholders.** 5 states only (Idle, Peck/Forage, Wander, Perch, Startled/Scatter on foot); flocking drift 0.5–1.5 m spacing, 4–12 per pile; scatter on elimination (10 m, 3 s) and alarm coo; scatter triggers (sprint within 2 m, shot within 15 m) work; **no** Flee, flight, personality, jitter, or replacement anywhere in the code. | Code inspection (the NPC script contains only the five states) + observed behaviour in a 5-minute session + a grep for the Phase 5 terms in the NPC scripts. | Five states only, confirmed by inspection; flocking and scatter observed; no Phase 5 term present. **Known limitation recorded:** eliminated placeholders are not replaced, so the flock depletes across a match. |
| AC-9 | **Match flow.** 15 s intro (movement/looking allowed, no elimination, timer not running); 5:00 timer; win at first to 300 (score 100 × correct − 50 × wrong; three correct reach 300 only with zero wrong — see §3.2 Scoring) or highest at timer; tie-break order (most correct → fewest wrong → earliest last correct); shared win if still tied; no sudden death/overtime; minimal menu + 3 How to Play screens; minimal match-end UI + debug UI. | A full local match played end-to-end on the PC; timer and win condition observed; PLUS the accelerated-clock fixture and the scripted tie-break fixture (both defined in §11.1, test-only): the accelerated clock runs the same match logic headless at 60× so a full 5:00 match completes in ~5 s of real time, verifying the timer, the first-to-300 end (the match ends as soon as a score reaches 300 — tested with two scripted cases: three correct with zero wrong ends the match at 300, and three correct with one wrong leaves the score at 250 and the match running until a fourth correct reaches 350), and the timer end; the scripted tie-break fixture sets the scoreboard to defined tied states and verifies each tie-break step in order. The fixtures and the live playthrough must agree on the end state. | A complete match runs start to finish with no crash and the correct end state; the accelerated-clock fixture and the scripted tie-break fixture both produce the correct end state for every tested case, agreeing with the live playthrough. |
| AC-10 | **HUD and identity rules.** Score top-centre, timer top-right, cooldown radial near Aim; no minimap, no elimination feed, no name tags/outlines/icons over any pigeon; no LISTEN button; no scope glint; no streak indicator of any kind; no results screen (match end is the minimal end UI). | Screenshot review against the list. | Every listed element present/absent exactly as specified. |
| AC-11 | **The core loop, end to end (Master Plan criterion).** A tester (Masum) can move, switch camera mode, identify/target, eliminate, and see correct scoring/penalties in one continuous local session. | Masum plays the greybox on his PC and confirms each step, with a clip. | All five steps confirmed by the tester. This is the Phase 3 gate — it does not pass on a developer's word alone. |
| AC-12 | **Tests run.** GDScript unit tests (scoring, flight state machine, timer/win logic) pass headless on the VM; at least one headless integration test boots the match scene, simulates inputs, and asserts state. | Headless test run log, committed with the code. | All tests pass; a failing test blocks the stage it belongs to. |
| AC-13 | **Capture delivered.** A short video (screen capture from the PC) shows the real core loop: movement, camera switch, aiming, an elimination, and the score changing. | Video file in the repo's docs or handed to the user. | The video shows the actual prototype, including any visible roughness — not a staged ideal. |
| AC-14 | **Bugs and limitations documented.** Every known critical bug and every prototype limitation is written in the test log, with severity and reproduction steps. No crash occurred in the acceptance playthrough. | Test log + bug list reviewed at the acceptance gate. | No unresolved crash; every known limitation is written down. |
| AC-15 | **Behavioural identification test.** A tester can identify the randomised scripted fixture (the test-harness stand-in for a human-controlled pigeon — see the limitation below) by observed behaviour alone (§3.4 tells I-1–I-7), with no name tags, outlines, icons, or other identification aids. | Three scripted rounds (Stage 3.7), each with a freshly randomised fixture profile: before each round the test harness draws, from a seeded random number generator with a different seed per round (seeds recorded in the test log, never reused across the three rounds), the fixture's spawn point, its waypoint sequence, the timing of each tell it shows, which tells it shows (at least two strong tells — I-1, I-2, I-4 — drawn at random), and the NPC count (8–12). The fixture is placed among the NPC placeholders at a seed-pile area. The tester observes the flock for up to 60 s, then names the human-controlled pigeon before firing and states which tell(s) they used. The test harness reveals the answer only after the tester commits, and the test log must confirm that each named tell actually occurred for that bird in that round — a correct name with no logged tell does not count. No identification aid is enabled (verified by screenshot/HUD check against AC-10). The seed, the drawn profile, and the tells the tester used are recorded per round. **What this test does NOT prove (recorded limitation):** the fixture is scripted — its behaviour is drawn from a fixed set of tells (I-1–I-5, I-7) by a seeded random number generator. A real human can behave in ways the fixture cannot (deception, novel routes, timing and choices a real player makes). Passing AC-15 demonstrates identification of randomised scripted fixture behaviour only; it does not prove a tester can identify a real human-controlled pigeon in a live match. Real-human identification is a prototype limitation, recorded in the limitations list (AC-14), and a future validation requirement: a multi-human playtest in Phase 6, when real opponents exist (the Phase 5 10-second NPC believability test is a separate gate and does not cover this). | Correct identification, with at least one logged tell named, in at least 2 of 3 rounds. A failed round is recorded with the tells the tester used and the tells that were absent — it is tuning evidence for Phase 5, not a reason to add an identification aid. Because each round's fixture profile is drawn fresh (new seed, new route, new tell timing), passing by memorising one round's fixture behaviour does not carry to the next round. Passing AC-15 is evidence about the fixture only — see the limitation in the verification column. |

**Proposed playtest targets (GDD §O.1 — targets, not pass/fail gates):** G1 — a new player should be wrong at least as often as right in their first matches; G3 — no perch may account for more than ~25% of eliminations in a match. These are measured in the Stage 3.7 playtest and recorded; missing them is a tuning note for Phase 5/7, not a Phase 3 failure.

---

## 6. Stages

Seven stages, in order. A stage begins only when its entry condition holds, and ends only when its exit criteria pass. Stages 3.2–3.6 build; Stage 3.7 proves.

### Stage 3.1 — Project setup

| | |
|---|---|
| **Goal** | The project exists, boots, and can be rebuilt from scratch. |
| **Entry** | Planning-package approval granted; kickoff confirmations complete (§10.4: AD-01, AD-02, baselines, placeholder-shot choice, working method); **and the separate Phase 3 implementation approval granted after kickoff (§12).** Stage 3.1 is the first implementation work — it does not begin on package approval alone, and its entry condition names the implementation approval explicitly so it cannot be read as permitting setup work before it. |
| **Work** | Create the private `pigeon-game` repo (ADR-11); create the Godot project from the §3.1 layout; pin Godot 4.8.x (check for 4.8.1; fallback 4.7.2 if 4.8.x has an export regression — R3/R4); install matching export templates; write `tools/setup.sh` (arch §12.3) and verify it on a bare VM; set the Mobile renderer + ETC2/ASTC; create `export_presets.cfg` with the proposed bundle ID and the 10-character placeholder Team ID; set up branches (`main` + `feature/*`); create the Codemagic account and confirm the free tier (R9/F-10); add `codemagic.yaml` to the repo; optionally run the Linux iOS export once (explicitly optional — not a gate, not an acceptance criterion, not pipeline validation). |
| **Pipeline evidence in this stage — two separate items** | (a) **Account and configuration evidence (Stage 3.1 exit):** Codemagic account exists, free tier confirmed at signup, `codemagic.yaml` present in the repo. This proves only that the account and the configuration exist. It is **not** iOS pipeline validation. (b) **iOS pipeline validation: NOT performed in Phase 3.** The unsigned Mac export that produces the `.xcodeproj`, the signed build, and TestFlight are Phase 10 gates. The unsigned export is not attempted in Phase 3. The optional Linux iOS export (AS-3) is explicitly optional, is not a gate, and is not pipeline validation either. This separation is stated here so nobody mistakes account + config evidence for a validated pipeline. |
| **Exit** | AC-1 passes (boots headless on the VM and in the editor on the PC from a fresh clone after `setup.sh`); the pinned version is recorded; the repo URL and branch rules are recorded; the Codemagic account + config evidence is recorded; pipeline validation status is recorded as NOT validated in Phase 3 (Phase 10 gate). |
| **Rough effort** | Small — 1–2 focused days. |

### Stage 3.2 — Greybox environment "Rooftop Row"

| | |
|---|---|
| **Goal** | The map exists as greybox geometry and is measurable against the spec. |
| **Entry** | Stage 3.1 exit passed. |
| **Work** | Build the 70 m × 50 m footprint; three rooftops (6/9/12 m) + street; parapets 1.0 m; 8 spawn points (3/2/2/1); 4 seed-pile zones; 3 water points; 12+ perch points (wires, parapets, pipes/ledges, AC/tank tops); plank bridge A–B and pipe crossing B–C (gaps 2–3 m); flight lanes; invisible walls + boundaries; auto-glide recovery for falling off; cover every 8–10 m along the four sampled routes R1–R4 (AC-2 verifies these four only); no unobstructed sightline over 30.0 m found in the sampled set (sampled verification by the headless measurement script defined in AC-2: 5 m grid sweep + 2.5 m offset second sweep + cover-gap measurement along the four fixed routes R1–R4 (exact geometry preferred; sampling fallback per AC-2) — not by eye, not by screenshot; sampled verification is not proof of every sightline); the four routes are built to their AC-2 coordinates (R1 street (0, 25) → (70, 25); R2 Roof A (4, 14) → (24, 14) at 6 m; R3 Roof B (27, 14) → (47, 14) at 9 m; R4 Roof C (50, 14) → (66, 14) at 12 m) and the roof footprints follow AC-2 (A x 4–24, B x 27–47, C x 50–66, all y 6–22); a debug free camera for inspection. Spawn-point and perch-point coordinates are chosen here (the GDD leaves them as Phase 3 greybox work) and recorded in the map notes. The measurement script and its measurement table are committed with the stage. |
| **Exit** | AC-2 passes (measurement table filed in the test log); a top-down screenshot with dimensions is filed as an illustration only. |
| **Rough effort** | Medium — 3–5 focused days. |

### Stage 3.3 — Placeholder pigeon + movement

| | |
|---|---|
| **Goal** | The pigeon moves, flies, perches, and pecks with the proposed numbers. |
| **Entry** | Stages 3.1 and 3.2 exit passed. |
| **Work** | Placeholder pigeon (primitive geometry, capsule collision — exact radius/height are Phase 3 tuning values, GDD §E.4, recorded when chosen); walk/scurry with acceleration/deceleration/turn rates; the 11-transition flight state machine; stamina 6 s + recharge 4 s (full only, timer restarts on early takeoff); glide; automatic landing (0.5 s recovery); out-of-bounds auto-glide; perching + free camera orbit; peck interaction (1.5 m, tap = one peck, chained bouts); drink placeholder pose; the 12 placeholder animation states as poses (Idle, Walk, Scurry, Turn, Peck, Takeoff, Flap, Glide, Land, Perch idle, Hit, Eliminated); unit tests for the state machine. |
| **Exit** | AC-3 and AC-4 pass; the capsule size and the chosen tuning values are recorded. |
| **Rough effort** | Large — 5–8 focused days (the flight state machine is the most intricate system in the phase). |

### Stage 3.4 — Cameras

| | |
|---|---|
| **Goal** | Both cameras work and the switch feels correct. |
| **Entry** | Stage 3.3 exit passed. |
| **Work** | Third-person follow camera (movement); scope first-person camera (2.5x, 0.6 s in, 0.3 s re-entry, 1.0 m/s scoped, 50% look sensitivity, circular vignette, sway steadying after 1 s still); scope-out on Aim release; no black flash; perched orbit; death-cam placeholder (5 s, direction only). |
| **Exit** | AC-5 passes, with a clip of the switch both ways. |
| **Rough effort** | Small–Medium — 2–3 focused days. |

### Stage 3.5 — NPC placeholders

| | |
|---|---|
| **Goal** | There are enough pigeons to hide among, behaving only within the five states. |
| **Entry** | Stages 3.2 and 3.3 exit passed (piles and perches must exist, and the player controller must exist so the interaction interface below can be implemented against it). |
| **Work** | The 5-state placeholder NPC (Idle, Peck/Forage, Wander, Perch, Startled/Scatter on foot) as a single local script; flocking drift to pile/flock centre (0.5–1.5 m spacing, 4–12 per pile); timed state changes (peck bout 2–6 s / 3–8 pecks; idle 1–4 s; wander 3–8 s; perch 8–20 s); scatter triggers (sprint within 2 m, shot within 15 m; elimination scatter 10 m for 3 s) + alarm coo; starting count chosen (small, e.g. 8–12) and scalable upward; **no** Flee, flight, personality, jitter, replacement, or 10-second test anywhere in this stage. **Player/NPC interaction interface (the contract Stage 3.5 implements against the Stage 3.3 player controller):** the NPC script exposes, read-only to the player systems, its current state (one of the five), position, and current pile/perch; the player controller exposes, read-only to the NPC systems, its position, movement state (walk/scurry/fly/perched), shot events (position + time of each shot), and elimination events. Interaction happens only through this contract, implemented as Godot signals: NPC scatter triggers on sprint within 2 m, shot within 15 m, and elimination scatter 10 m for 3 s + alarm coo. NPCs never read player identity, score, or camera state; player systems never read NPC identity (there is none — all NPC placeholders are identical). The interface is recorded in the stage notes with the signal names. |
| **Exit** | AC-8 passes, including the code inspection (five states only) and the grep for Phase 5 terms. |
| **Rough effort** | Medium — 3–4 focused days. |

### Stage 3.6 — Placeholder Seedshot + scoring + match flow

| | |
|---|---|
| **Goal** | The loop is playable end to end: aim, fire, score, respawn, match end. |
| **Entry** | Stages 3.3, 3.4, and 3.5 exit passed. |
| **Work** | Placeholder Seedshot: aim + fire + local hit test (raycast at the fire moment, local rules only — no lag compensation, no server validation; those are Phase 6); 8 s local cooldown; 30.0 m range (raycast clamped at 30.0 m from the muzzle); spreads (hipfire 8°, scoped 1.5°); fire-state blocks (airborne, gliding, scurrying, scoped-in, grace); the reproducible Seedshot fixture (29.0 m / 30.0 m / 31.0 m targets, placement tolerance ±0.1 m, three trials each — AC-6); scoring (+100 / −50 / 0, no streak, no streak counter, no streak indicator, no streak reset, no floor); the second-human test fixture (AC-7, test-only build flag); respawn (5 s, random spawn excluding death point) + grace (3 s, invisible to others, "Grace 3…2…1" indicator for the spawning player only); HUD (score, timer, cooldown radial; no minimap, no feed, no LISTEN button, no streak indicator); match flow (15 s intro, 5:00 timer, first to 300 (score 100 × correct − 50 × wrong; three correct reach 300 only with zero wrong — §3.2 Scoring) / highest at timer, tie-break, shared win, no overtime); minimal main menu + 3 How to Play screens; minimal match-end UI + debug UI (state, FPS, positions). |
| **Exit** | AC-6, AC-7, AC-9, and AC-10 pass. |
| **Rough effort** | Medium — 3–5 focused days. |

### Stage 3.7 — Playtest, fix pass, acceptance gate

| | |
|---|---|
| **Goal** | The prototype is proven by a tester, the evidence is filed, and the phase is ready for review. |
| **Entry** | Stages 3.1–3.6 exit passed. |
| **Work** | Headless unit + integration test run (AC-12), including the accelerated-clock fixture and the scripted tie-break fixture (§11.1); Masum's full playtest on his PC against the AC-11 checklist (move, camera switch, identify/target, eliminate, scoring) with clips; the behavioural identification test (AC-15, three scripted rounds with the second-human test fixture, each round with a freshly randomised fixture profile — new seed, new route, new tell timing — so memorisation cannot pass the test); the G1/G3 playtest targets measured and recorded; bug log (severity + reproduction steps) with a fix pass for critical bugs; the capture video (AC-13); the limitations list (AC-14); the acceptance review with the user. |
| **Exit** | AC-11, AC-12, AC-13, AC-14, and AC-15 pass; the user approves Phase 3. |
| **Rough effort** | Medium — 3–5 focused days (including Masum's playtest time and the fix pass). |

**Stage dependencies:** 3.2 ← 3.1; 3.3 ← 3.1, 3.2; 3.4 ← 3.3; 3.5 ← 3.2, 3.3; 3.6 ← 3.3, 3.4, 3.5; 3.7 ← all. No stage starts before its entry condition holds. If a stage's exit fails, the stage is fixed and re-tested — the phase does not advance past it.

**Total rough effort:** ~17–30 focused days across the seven stages. At 2–4 focused sessions a week, that is roughly 4–8 calendar weeks. These are **planning estimates, not commitments**: they assume no mid-phase baseline change, no engine-version surprise at setup, and Masum's playtest turnaround within a few days of each request. The estimate is re-confirmed at kickoff and re-checked at each stage gate.

---

## 7. Resources — available vs missing

Classification follows Phase 0: `Verified available` / `Available with setup` / `External dependency` / `Unavailable` / `Not tested`. Costs are $0 for Phase 3 unless stated.

### 7.1 Available

| Resource | Status | Notes |
|---|---|---|
| Muse VM (Linux, 7.8 GB RAM, 4 vCPUs, 146 GB free, no GPU/display) | Verified available | Headless Godot, headless tests, Blender headless. No GUI work on the VM. |
| Masum's PC (Windows 11 Pro 25H2, Ryzen 5 5600G, 32 GB RAM, integrated Radeon) | Verified available | Runs the Godot editor and the greybox for visual checks and playtests. No discrete GPU — editor work only, no heavy rendering. |
| Masum's iPhone 12 Pro | Verified available | The test device. **Not needed in Phase 3** (device testing is Phase 10); listed here so its availability is not re-questioned later. |
| GitHub account `emo412` (connected) | Verified available | The private `pigeon-game` repo is created from it in Stage 3.1. |
| Internet access + downloads | Verified available | Godot (~70–125 MB), export templates (~1.3 GB), Blender — all reachable (Phase 0). |
| Blender (via `tools/setup.sh`) | Available with setup | Re-installed by the setup script on a fresh VM (Phase 0 finding: system packages do not survive VM replacement). Used for placeholder geometry if needed; most greybox geometry is Godot primitives. |
| Phase 0–2 documents (GDD, architecture, ADRs, Risks, ledger) | Verified available | The design basis for every stage. |
| Masum as playtester | Available with setup | His playtest time is the pacing item for Stage 3.7 — scheduled explicitly, not assumed. |

### 7.2 Missing / not yet in place (all are Stage 3.1 setup items, not blockers)

| Resource | Status | What happens |
|---|---|---|
| Godot 4.8.x + matching export templates | Not installed anywhere | Installed in Stage 3.1 (`tools/setup.sh` on the VM; free download on the PC). Pin the exact patch at setup; check for 4.8.1. |
| Private repo `pigeon-game` | Not created | Created in Stage 3.1 (ADR-11). |
| `tools/setup.sh`, project skeleton, export presets | Not written | Written in Stage 3.1. |
| Codemagic account | Not created | Created in Stage 3.1; free tier confirmed at signup (R9/F-10). Account + configuration only — not pipeline validation (Phase 10 gate). |
| Bundle ID (`me.masum-emo.pigeon`, PROPOSED) | Not registered | Written into `export_presets.cfg` in Stage 3.1; **not registered anywhere** until the user approves it. Registration is free but waits for approval. |
| Placeholder Team ID (10 characters) | Not set | Written into the committed preset in Stage 3.1; the real Team ID is injected by CI from secrets (Phase 10). |

### 7.3 Not needed in Phase 3 (do not acquire)

| Resource | Status | Notes |
|---|---|---|
| Mac / Xcode | Unconfirmed ownership — **not needed** | B-1 does not block Phases 3–9. No Mac is bought, borrowed, or rented for Phase 3. |
| Apple Developer account ($99/year) | Not created — **not needed until Phase 10** | AD-11: create it when TestFlight is near, not now (it buys 12 months; creating it now burns months before anything exists to test). |
| VPS (DigitalOcean Singapore $24/month) | Not ordered — **not needed until Phase 6** | $0 in Phase 3. |
| Nakama, PostgreSQL, allocator | Not installed — **Phase 6** | No backend in the prototype. |
| Paid assets, paid tools, paid services | None | $0. If a tool needs payment, it is not used (user instruction, 25 Dec 2026). |

---

## 8. Risks, dependencies, unresolved decisions

### 8.1 Phase 3 risks

| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| PR-1 | **A gameplay baseline changes mid-phase.** The five baselines are PROPOSED, not approved; a change to (say) the Seedshot cooldown or the match length reworks Stages 3.3/3.6. | Medium | Medium | The §3.2 numbers are frozen as the test baseline at kickoff; any change is recorded as a scope change and the affected stage is re-tested. The user is asked to confirm the five numbers by name at kickoff. | Kickoff |
| PR-2 | **The flight state machine is the most intricate system in the phase** (11 transitions, stamina/recharge rules, glide/landing edge cases). Bugs here cascade into cameras and Seedshot. | Medium | High | Stage 3.3 is the largest stage; every transition gets a unit test (AC-4 checklist); flight is built and tested before cameras and Seedshot depend on it. | Stage 3.3 |
| PR-3 | **Godot 4.8.x surprise at setup** — a 4.8.1 release, a template mismatch, or an export regression (Risks R3/R4). | Medium | Medium | Pin at setup; verify version + templates + a headless boot before any game code; fallback 4.7.2 (ADR-01); never upgrade mid-phase. | Stage 3.1 |
| PR-4 | **Scope creep** — NPC AI, online play, finished art, or sound slipping into the greybox (Risk R11). | Medium | Medium | The scope rule (§1.2): the 18-row table is the control; any addition needs approval as a scope change. Stage gates check the NOT list (§9) at each exit. | Every stage |
| PR-5 | **No visual testing on the VM** (no GPU/display). A greybox that only ever runs headless can hide visual/camera bugs until Masum's PC run. | High (it is the setup, not a chance) | Medium | Every stage's exit includes a PC check (editor run + screenshot/clip); Masum's playtests are scheduled, not left to chance. | Every stage |
| PR-6 | **Masum's availability as playtester.** He is a student with a job campaign and coursework; playtest turnaround is the pacing item for Stage 3.7. | Medium | Medium | Playtests are requested as explicit steps with a checklist and clips; async (he records and reports) rather than live sessions. No stage is marked done on an unplayed build. | Stage 3.7 |
| PR-7 | **Touch controls untested on a device until Phase 10.** The Phase 3 prototype is tested with keyboard/mouse; touch feel may differ. | High | Low for Phase 3 | The control scheme is defined once (input actions); the touch layout is present as placeholder UI; feel tuning is explicitly deferred to Phase 10 and recorded as a limitation. | Stage 3.6 → Phase 10 |
| PR-8 | **Placeholder-shot ambiguity** (GDD row 19). The GDD says the prototype "tests aiming with a placeholder shot" while the online version needs "the real tool, cooldown, and range". | Low | Low | This package proposes the local-rules placeholder (§3.2 open point). The user confirms the choice at kickoff; either way it is a one-line scope change, not a redesign. | Kickoff |
| PR-9 | **Codemagic free tier** (Risks R9, F-10). It was cut from 500 to 250 minutes once; it may shrink again. | Medium | Low for Phase 3 | Confirm the tier at signup in Stage 3.1; Stage 3.1 records only the account and configuration, and no pipeline validation is performed in Phase 3, so no build minutes are needed for it. | Stage 3.1 |
| PR-10 | **Tuning values are undecided** — capsule radius/height (GDD §E.4) and exact spawn/perch/prop coordinates (GDD §I, §O.6) are Phase 3 greybox work, not design decisions. | High | Low | Tuning time is inside Stages 3.2/3.3; every chosen value is recorded in the map/controller notes when fixed. | Stages 3.2–3.3 |

### 8.2 Dependencies

| # | Dependency | Needed by | Status |
|---|---|---|---|
| D-1 | Phase 2 Completed (architecture, ADRs, Risks) | All stages | **Done** — Revision 2.3 pushed 25 Dec 2026, commit `6244053f`, verified. |
| D-2 | User approval of this package | Stage 3.1 | **Waiting** — this package is the request. |
| D-3 | The five baseline numbers confirmed by name at kickoff (OD-02, OD-04, OD-05, OD-06, OD-08) | Stages 3.3, 3.6 | Open — asked at kickoff; the §3.2 frozen values are used until the user changes them. |
| D-4 | Godot pin (AD-01) + bundle ID (AD-02) confirmed at kickoff | Stage 3.1 | Open — pinned/used at setup. |
| D-5 | Masum's PC available for editor runs + playtests | Stages 3.2–3.7 | Available; scheduled per stage. |
| D-6 | Private repo `pigeon-game` created | Stage 3.1 | Not created — Stage 3.1 work. |

### 8.3 Unresolved gameplay decisions (OD-01–OD-27, Phase 3 relevance)

All 27 decisions are **PROPOSED — AWAITING USER APPROVAL**. None is approved by this package.

**Shape the greybox (frozen as the §3.2 baseline for the prototype; a change is a scope change):** OD-02 (human count 4–8, recommended 6 — prototype uses 1 human + NPCs), OD-03 (NPC count 24/30/36 — prototype starts smaller and scales up), OD-08 (Seedshot as the MVP tool), OD-15 (map "Rooftop Row"), OD-21 (no-labels / no-outlines identity rule — governs the prototype HUD too). OD-23 (Listen inclusion) is **not** in this group — Listen is deferred to Phase 6 (see the deferred group below); the inventory freeze it required was met by GDD Revision 3, and the only Phase 3 trace of Listen is the verified absence of the LISTEN button (AC-10).

**Affect Phase 3 through balance/tuning during playtesting:** OD-04 (match 5:00), OD-05 (+100), OD-06 (−50), OD-07 (win 300 only — the streak bonus +25 is online-only, Phase 6, and has no Phase 3 effect), OD-09 (respawn 5 s + grace 3 s), OD-18 (tie-break), OD-22 (no score floor), OD-27 (respawn camping / spawn randomisation), OD-19 (no fall damage in MVP). OD-12 (Listen limits) is **not** in this group — Listen is deferred to Phase 6 and has no Phase 3 test or balance claim (see the deferred group below).

**Deferred — not Phase 3:** OD-01 (working title), OD-10 (lobby/matchmaking — Phase 6), OD-11 (spectator — post-MVP), OD-12 (Listen limits — Phase 6; no Listen test, no Listen balance claim, no LISTEN button in the prototype), OD-13 (age rating — Phase 11), OD-14 (monetisation — none in MVP; see the clarification below), OD-16 (disconnect — Phase 6), OD-17 (NPC replacement — Phase 5), OD-20 (minimap — post-MVP), OD-23 (Listen inclusion and placement — Phase 6; no Listen behaviour in any prototype system), OD-24 (cosmetics — Phase 4/6), OD-25 (match cancellation — Phase 6 lifecycle), OD-26 (reporting — Phase 6).

**Correction — 'Blocks Phase 2' flags (Revision 1):** the OD document's 'Blocks Phase 2? Yes' flags are historical. They described what Phase 2 needed before it was planned. Phase 2 is Completed (25 Dec 2026, commit `6244053f`), so no decision blocks Phase 2 any longer. For the three decisions named in review: OD-02's match-size rule was consumed by Phase 2 (NPC counts, server load, map budgets) and is now a frozen test baseline for Phase 3; OD-08's tool data model was consumed by Phase 2 and is implemented in Phase 3 as the placeholder shot; OD-21's identity-data rule was consumed by Phase 2 (clients never receive identity data) and now governs the prototype HUD (AC-10). The OD document itself is not edited in this revision — the Master Plan, GDD, and OD document are untouched per the user's restriction — so the authoritative current status of these flags lives in this section.

**Clarification — OD-14 and Phase 2 (Revision 1):** OD-14's 'Blocks Phase 2? Yes, in the negative sense' meant only that Phase 2 had to record the no-store decision so it did not build a store. Phase 2 is Completed and the architecture contains no store, payment, or receipt system — the negative block is resolved, with the architecture itself as the evidence. No further action is required in Phase 3; monetisation remains deferred to post-MVP and the cosmetic store is in the NOT list (§9).

**The decision the user is asked to make at kickoff:** confirm the five baseline numbers by name (OD-02, OD-04, OD-05, OD-06, OD-08) as the frozen test baseline for Phase 3 — or change any of them before building starts. Confirming them as a *test baseline* does not approve them as final game decisions; they stay PROPOSED — AWAITING USER APPROVAL until the user approves them by name in the GDD review.

---

## 9. What Phase 3 must NOT implement

Anything in this section belongs to a later phase (or is not in the MVP at all). If it appears in a Phase 3 build, it is scope creep, and the stage gate fails it.

| Must NOT implement | Belongs to | Source |
|---|---|---|
| Online multiplayer: Nakama, match server, allocator, ENet, match tokens, PostgreSQL | Phase 6 | GDD §N.2 "Phase scope"; arch §4–§6 |
| Server-authoritative hit validation, lag compensation, results + ACK flow | Phase 6 | Arch §5.2, §4.5 |
| The full Seedshot tool as a server-validated system (online row 19) | Phase 6 | MVP-Scope row 19 (prototype: placeholder shot only) |
| Streak bonus +25 (online row 20) | Phase 6 | MVP-Scope row 20 |
| 4–8 human players in one match (online row 21) | Phase 6 | MVP-Scope row 21 (prototype: 1 human + NPCs) |
| NPC counts 24/30/36 + NPC replacement ~10 s (online row 22) | Phase 5 (counts/replacement) | MVP-Scope row 22; GDD §G.8 |
| NPC behavioural variation, personality seeds, ±20% jitter, 10-second test (online row 23) | Phase 5 | MVP-Scope row 23; GDD §G.7 |
| Listen cue (online row 24) — no LISTEN button in the prototype HUD | Phase 6 | MVP-Scope row 24; GDD §D.5, §J.4, §J.5 |
| Scope glint 0.5 s (online row 25) | Phase 6 | MVP-Scope row 25 |
| Matchmaking lobby (online row 26) | Phase 6 | MVP-Scope row 26; GDD §C.2 |
| Online match creation + joining (online row 27) | Phase 6 | MVP-Scope row 27 |
| Server-validated hit detection and scores (online row 28) | Phase 6 | MVP-Scope row 28 |
| Latency tolerance / fire-moment validation (online row 29) | Phase 6 | MVP-Scope row 29 |
| Results screen (online row 30) | Phase 6 | MVP-Scope row 30 |
| Full settings + accessibility (online row 31) — prototype may have a subset | Phase 6 | MVP-Scope row 31 |
| Full sound set (online row 32) — prototype may use placeholder tones | Phase 8 | MVP-Scope row 32 |
| Spatial audio (online row 33) — prototype may use plain stereo | Phase 8 | MVP-Scope row 33 |
| Post-match report button (online row 34) | Phase 6 | MVP-Scope row 34 |
| XP + levels + 3 free starter tints (online row 35) | Phase 6 | MVP-Scope row 35 |
| Disconnect / reconnect handling (online row 36) | Phase 6 | MVP-Scope row 36; GDD §C.7 |
| Finished pigeon model + the 4 further animation states (Drink, Scatter, Scope/Aim, Rest) | Phase 4 | MVP-Scope row 18; GDD §E.7 |
| Full 8-state NPC AI (Flee, Takeoff/Fly, Land) + navigation + difficulty tuning | Phase 5 | GDD §G.2; Master Plan §5 Phase 5 |
| Polished map, props, readability pass | Phase 7 | Master Plan §5 Phase 7 |
| Sound design (full set, spatial audio) | Phase 8 | Master Plan §5 Phase 8 |
| Lighting, atmosphere, time-of-day, weather | Phase 9 | Master Plan §5 Phase 9 |
| iPhone touch tuning, optimisation, device testing, TestFlight | Phase 10 | Master Plan §5 Phase 10 |
| QA, beta, release preparation, store submission | Phase 11 | Master Plan §5 Phase 11 |
| Cosmetic store, hats, trails, extra tints (post-MVP row 37) | Post-MVP | MVP-Scope row 37 |
| Minimap, elimination feed, spectator mode, bot backfill, aim assist, lock-on, melee/traps, permanent elimination, second map, monetisation, store, ads, loot boxes, voice/text chat | Not in the MVP | GDD §N.5; MVP-Scope "What is NOT in the MVP" |

---

## 10. Implementation plan (proposed working method)

### 10.1 Who does what (proposal — confirm at kickoff)

| Actor | Does | Does not do |
|---|---|---|
| **Muse (on the VM)** | Builds the Godot project headless: scenes, GDScript, unit + headless integration tests, `tools/setup.sh`, repo + branch management, test logs, capture assembly. Reports exact paths, hashes, and test results after each stage. | No GUI work on the VM (no GPU/display); no playtesting in place of Masum; no iOS build on the VM. |
| **Masum (on his PC)** | Runs the Godot editor; visual checks and playtests per stage; records clips and the AC-11 acceptance playthrough; confirms or rejects each stage gate; owns all account/payment decisions (none in Phase 3). | No code is required from him — review and playtest only, unless he chooses otherwise. |
| **ChatGPT (reviewer)** | Reviews each stage's work against the GDD before merging, as in Phases 1–2. | Does not approve phases — the user is the final approver (Master Plan §6). |

### 10.2 Method (from arch §12.4, applied to Phase 3)

- **Repository:** new private `pigeon-game` (ADR-11). `main` is always releasable for its stage; work happens on short-lived `feature/<name>` branches; no direct commits to `main` for game code. Docs may commit directly when they are the deliverable (as in Phases 1–2).
- **Commits/checkpoints:** a commit per completed step within a stage; a stage merges only when its exit criteria pass and the user has seen the evidence. The sync record pattern from Phases 1–2 (hash-verified read-back) is used for every push.
- **Review:** every game-code change is reviewed against the GDD (user + ChatGPT) before merging. No silent changes to gameplay decisions (Master Plan §4.5/§7).
- **Engine discipline:** pin at setup (AD-01); never upgrade mid-phase; export templates match the editor exactly.
- **Licences:** every asset gets one line in `assets/ATTRIBUTION.md` (file, source URL, licence, date fetched). No asset without a licence line ships (arch §3.4).
- **Evidence:** build logs, test results, screenshots/clips, source commits, issue records (Master Plan §4.6). A stage is not marked done on a claim — only on evidence (Master Plan §1, §6).
- **Guardrail:** DONE > PERFECT. If a stage's exit criterion cannot be met as specified, the stage records the miss and the proposed correction instead of polishing indefinitely — and the user decides.

### 10.3 Order of work

Stages run in the §6 order (3.1 → 3.7), with the §6 dependencies. Within a stage, the order is: write the smallest runnable piece first, test it headless, then show it on the PC. No stage starts before its entry condition holds.

### 10.4 What happens at kickoff (the first session after planning-package approval)

1. The user confirms the five baseline numbers by name as the frozen test baseline (§8.3), or changes any of them.
2. The user confirms the placeholder-shot choice (§3.2 open point).
3. The user confirms AD-01 (Godot pin approach) and AD-02 (bundle ID `me.masum-emo.pigeon`).
4. The user confirms the working method (§10.1) — or changes it.
5. Stage 3.1 begins — **only after the user separately approves Phase 3 implementation** (see §12). Nothing in §10.4 is implementation; it is a 10-minute confirmation before building starts, and it does not authorise building.

---

## 11. Testing plan

### 11.1 Test levels (arch §10.5, §12.5)

| Level | Where | When | What it proves |
|---|---|---|---|
| GDScript unit tests | VM, headless | Every system as it is built (Stages 3.3, 3.6) | Pure logic: scoring (+100/−50/0, no floor, **no streak state exists**), the win threshold (three correct with zero wrong = 300 and the match ends; three correct with one wrong = 250 and the match continues; four correct with one wrong = 350 and the match ends), flight state machine transitions, timer/win/tie-break logic, cooldown/range helpers. |
| Headless integration tests | VM, headless | Stages 3.2–3.6 | Boot the match scene, simulate inputs, assert state (scores, timers, NPC counts, spawn/grace behaviour). Includes the map measurement script (AC-2: sightline grid sweep + offset second sweep + cover-gap measurement along routes R1–R4 (exact geometry preferred; sampling fallback per AC-2)), the second-human test fixture (AC-7 fixed script; AC-15 randomised profile per round), the accelerated-clock fixture and the scripted tie-break fixture (AC-9). No display needed. |
| Greybox playtest | Masum's PC (Godot editor) | Each stage's exit + Stage 3.7 | Movement feel, camera feel, aiming, elimination, scoring — the AC checklist. |
| Acceptance playthrough | Masum's PC | Stage 3.7 | AC-11: the full core loop in one continuous session, confirmed by the tester. |
| Capture | Masum's PC (screen capture) | Stage 3.7 | AC-13: the short video of the real loop. |

**Test fixtures (test-only — defined here, used by the criteria named):** (a) **Second-human test fixture** (AC-7, AC-15): a scripted pigeon entity flagged in the test harness as human-controlled, spawned by the headless integration test and by a debug command in the editor build only; driven by a recorded input script through the same player-controller code path as the human tester, so it exhibits the identification tells I-1–I-5 and I-7 (§3.4). For AC-15 the harness randomises the fixture's profile per round — spawn point, waypoint sequence, tell timing, which tells it shows (at least two strong tells, I-1/I-2/I-4, drawn at random), and NPC count 8–12 — from a seeded random number generator with a different seed per round (seeds recorded in the test log, never reused across rounds), so the fixture cannot be identified by memorising a fixed route or timing. For AC-7 the fixture uses a fixed script (scoring, not identification, is under test). The fixture is a scripted stand-in, not a real human: AC-15's conclusion is limited to identification of randomised scripted fixture behaviour (see AC-15's recorded limitation). Its human flag is visible only to the test harness; it is never rendered, never shown in the HUD, and never sent to any other system. Disabled in the normal prototype build (test-only build flag); cannot appear in the acceptance playthrough. (b) **Accelerated-clock fixture** (AC-9): a debug time-scale parameter in the match state machine (test builds only) that advances the match timer at 60×, so a full 5:00 match completes in ~5 s of real time; the timer, win, and end-state logic are identical — only the clock rate changes. (c) **Scripted tie-break fixture** (AC-9): sets the scoreboard to defined tied states and runs the tie-break order step by step (most correct → fewest wrong → earliest last correct → shared win). (d) **Seedshot fixture** (AC-6): fixed firing position with stationary fixture pigeons at exactly 29.0 m, 30.0 m, and 31.0 m, placement tolerance ±0.1 m. (e) **Map measurement script** (AC-2): the 5 m grid sightline sweep plus the 2.5 m offset second sweep (305 sample points total) and the four-route cover-gap measurement along the fixed routes R1–R4 — exact intersection segments from the geometry (one interval per continuous segment, merged only where they touch or overlap), with a 0.25 m sampling fallback (present samples only; spans between samples are unverified unless continuity is independently established — see AC-2) only where exact geometry is impractical. The sightline sweep is sampled verification only: it proves nothing about unsampled sightlines, and the four sampled routes prove nothing about unsampled movement routes (see AC-2). The cover-gap measurement is exact when the exact-geometry method is used; the fallback does not certify a pass — it returns UNVERIFIED (treated as FAIL) unless continuity is independently established for every span, and it must pass the two test cases in AC-2: the 0.10 m test case (two segments separated by a 0.10 m gap entirely between adjacent samples: no continuous covered interval reported, no pass certified) and the multi-sliver test case (three small cover sections hidden between adjacent samples inside a 9.00 m measured gap: the true maximum gap is 2.30 m, so the measured gap overestimates it by 6.70 m — no less-than-0.5 m error bound is claimed). All five fixtures are test-only; none of them is a game feature, and none of them may appear in the acceptance playthrough build.

### 11.2 What is NOT tested in Phase 3

- No network tests (no network exists yet — Phase 6).
- No device tests (no iPhone build yet — Phase 10).
- No performance-budget validation (budgets are Phase 10; Phase 3 records editor FPS on the PC as information only).
- No NPC believability test (the 10-second test is the Phase 5 gate).
- No streak tests — no streak exists in the prototype (streak bonus is online-only, Phase 6); the tests assert that no streak state exists.
- No Listen tests — Listen is deferred to Phase 6 (OD-12, OD-23); no Listen behaviour exists in the prototype.
- No iOS pipeline validation — the Codemagic account + configuration recorded in Stage 3.1 is evidence of the account and the config only; pipeline validation (unsigned export, signed build, TestFlight) is a Phase 10 gate.

### 11.3 Bug handling

- Every bug found gets a line in the bug log: what happened, how to reproduce it, severity (Critical / Major / Minor), stage found in.
- **Critical** (crash, or a core-loop step that cannot be completed) blocks the stage it belongs to until fixed.
- Major/Minor bugs are fixed in the Stage 3.7 fix pass or recorded as known limitations (AC-14).
- A bug that invalidates a Phase 1/2 decision is reported to the user as a scope question, not fixed silently.

### 11.4 Acceptance review (the Phase 3 gate)

The Stage 3.7 output is: the runnable prototype (repo, commit hash), the headless test log (including the fixture runs for AC-2, AC-6, AC-7, AC-9, and AC-15), the AC checklist with evidence per criterion (AC-1–AC-15), the capture video, the bug log, and the limitations list. The limitations list includes the AC-2 sampled-verification limitation (unsampled sightlines unverified; four sampled routes only) and the AC-15 real-human identification limitation (fixture only, not real humans). The user reviews that package and approves (or asks for fixes). **Phase 3 is Completed only on that approval.** Phase 4 begins only on a separate explicit approval.

---

## 12. Roadmap and approval sequence — proposal only

The roadmap update is a separate proposal: **`Phase-3-Roadmap-Proposal.md`** (delivered with this package, v1.8 Revision 8). It proposes:

- Phase 2 → **Completed** 25 Dec 2026 (Revision 2.3 pushed, commit `6244053f`, verified).
- Phase 3 → **Planning package delivered** (this document, v1.8 Revision 8), **awaiting approval**; implementation **Not Started**.
- Phases 4–11 → unchanged (Not Started).
- Next permitted action → *Planning-package approval permits only the agreed planning/documentation updates and kickoff; Phase 3 implementation requires a separate explicit approval after kickoff. No installation, download, repository creation, coding, or push is authorised before that implementation approval. Stage 3.1 begins only after it.*

**Nothing in that file is applied to the Master Plan or the Progress Ledger until the user approves it.** This package does not modify the Master Plan, the GDD, the architecture, or the ledger — those files are untouched by this planning work, per the user's restriction.

**Approval sequence (unambiguous — this is the whole sequence, in order):**

1. **Planning package approval** permits only two things: (a) applying the agreed planning/documentation updates — the roadmap proposal applied to Master Plan §5/§10 and the ledger session entry; and (b) holding the kickoff confirmations (§10.4). It permits nothing else.
2. **Kickoff** confirms the proposed test baselines by name (OD-02, OD-04, OD-05, OD-06, OD-08) and the setup decisions (AD-01 Godot pin, AD-02 bundle ID, the placeholder-shot choice, the working method). Confirming them as a test baseline does not approve them as final game decisions. Kickoff performs no installation, download, repository creation, coding, or push — it is a confirmation session only, and it does not authorise building.
3. **Phase 3 implementation requires a separate explicit approval after kickoff.** Planning-package approval is not implementation approval.
4. **No installation, download, repository creation, coding, or push happens before that implementation approval.** Stage 3.1 begins only after it — its entry condition (§6, Stage 3.1) names the implementation approval explicitly.

---

## 13. Documentation notes (not blockers)

Two stale headers were noticed while preparing this package. Neither blocks Phase 3; both are recorded here so they are fixed deliberately in a future docs update, not silently.

1. **GDD-v1.0.md (Revision 3) still says "DRAFT FOR USER REVIEW. Phase 1 is not Completed."** Phase 1's baseline was approved 25 Dec 2026, but the file header was written before that approval and never updated. The content is the approved Revision 3 baseline; only the header is stale.
2. **The local rev2.3 Phase 2 files still say "LOCAL ONLY — NOT YET PUSHED — awaiting user approval" and "Phase 2 is not Completed."** Revision 2.3 was pushed 25 Dec 2026 (commit `6244053f`) and Phase 2 is Completed; the headers predate the push. The GitHub copies carry the same headers. A header-only correction can be made in a future docs commit; it is not part of Phase 3 scope and is not done here (the user restricted this work to new planning files).

---

## Appendix A — Traceability

| Master Plan | GDD / MVP-Scope | Architecture | This package |
|---|---|---|---|
| §5 Phase 3 (greybox, local first, deliverable + acceptance) | §N.2 rows 1–18 (prototype); §G.2 (5-state NPC); §E.3 (flight); §F.2 (Seedshot); §I (Rooftop Row) | §2.2 (Godot pin), §3.1 (layout), §3.2 (autoloads), §3.3 (authority), §7.2 (greybox NPC), §10.3 (setup), §12 (workflow) | §1, §3, §6 |
| §4 principles (greybox first, server authority, iPhone-first, evidence) | §N.1 scope rule; §N.5 one map/tool/mode | §1.1 requirements; §14 limitations | §1.2, §2.2, §9 |
| §6 phase control (Completed needs evidence) | §O.1 playtest targets G1/G3 | §12.4 definition of done | §5, §11.4 |
| Phase 5 (NPC AI) | §G.2, §G.7 (8-state, 10-second test) | §7 (NPC architecture) | §3.3, §9 |
| Phase 6 (online) | §N.2 rows 19–36 | §4–§6 (Nakama, allocator, tokens, lag comp) | §2.2, §9 |
| §3 (identify human pigeons — APPROVED) | §D.1 (no labels), §D.6/§K.3 (cooing), §G.2 (5-state NPC) | §5.2 (server-side identity handling; clients never receive identity data) | §3.4, §5 AC-15 |
| §6 (evidence) | — | §12.5 (headless tests) | §11.1 fixtures (second-human, accelerated clock, tie-break, Seedshot, map measurement) |

## Appendix B — Sources used for this package

- `Pigeon_Game_Master_Project_Plan_v1.md` v1.0 (Master Plan §3, §4, §5 Phases 3–11, §6, §10).
- `GDD-v1.0.md` Revision 3 (commit a9f046c9) — §§A–O, canonical proposed numbers, §G.2, §N.1/§N.2/§N.5, §O.1, §O.5.
- `MVP-Scope.md` Revision 3 — the 37-row inventory (18 prototype + 18 online + 1 post-MVP) and the "Phase scope" / "What is NOT in the MVP" sections.
- `GDD-Open-Decisions.md` Revision 3 — OD-01–OD-27 with Phase 3 relevance.
- `Technical-Architecture-v1.0.md` v1.3 (Revision 2.3, commit `6244053f`) — §§1–14, Appendices A–B.
- `Architecture-Decision-Records.md` (ADR-01–ADR-13) and `Architecture-Risks-and-Open-Decisions.md` (R1–R12, AD-01–AD-12, F-1–F-13).
- `Progress-Ledger-2026-12-25.md` (final, hash `140c6100…`) — Phase 2 Completed 25 Dec 2026; next permitted action: Phase 3 begins only on explicit approval.
- `Pigeon_Game_Phase_3_Revision_8_Correction_Report.md` — the 1 correction this revision (v1.8) addresses, with the exact changed sections. (Revision 7's report, `Pigeon_Game_Phase_3_Revision_7_Correction_Report.md`, addressed the 1 correction in v1.7; Revision 6's report, `Pigeon_Game_Phase_3_Revision_6_Correction_Report.md`, addressed the 1 correction in v1.6; Revision 5's report, `Pigeon_Game_Phase_3_Revision_5_Correction_Report.md`, addressed the 1 correction in v1.5; Revision 4's report, `Pigeon_Game_Phase_3_Revision_4_Correction_Report.md`, addressed the 3 corrections in v1.4; Revision 3's report, `Pigeon_Game_Phase_3_Revision_3_Correction_Report.md`, addressed the 3 corrections in v1.3; Revision 2's report, `Pigeon_Game_Phase_3_Revision_2_Correction_Report.md`, addressed the 5 corrections in v1.2; Revision 1's report, `Pigeon_Game_Phase_3_Revision_1_Correction_Report.md`, addressed the 12 corrections in v1.1.)

*End of planning package. Awaiting user review and explicit approval before any Phase 3 work begins.*
