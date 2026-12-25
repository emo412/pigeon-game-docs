# Technical Architecture — Pigeon Multiplayer Game v1.0

**Document:** `Technical-Architecture-v1.0.md`
**Date:** 25 December 2026
**Phase:** Phase 2 — Technical Architecture (In Progress — awaiting ChatGPT review and user approval)
**Companion documents:** `Architecture-Decision-Records.md` (ADR-01–ADR-13), `Architecture-Risks-and-Open-Decisions.md` (risks, open decisions, future-fix backlog)
**Design baseline:** `GDD-v1.0.md` (Revision 3, commit a9f046c9), `GDD-Open-Decisions.md` (OD-01–OD-27), `MVP-Scope.md` (37-row inventory)
**Source of truth:** `Pigeon_Game_Master_Project_Plan_v1.md` (v1.0)
**Evidence base:** `Phase-0-Capability-and-Environment-Audit-2026-12-25.md` (corrected 25 Dec 11:47)
**Status:** DRAFT FOR REVIEW. Phase 2 is **not** Completed. Nothing in this document is a final decision until the user approves it.

## How to read this document

Every claim carries one of four labels. Do not treat them as interchangeable.

| Label | Meaning |
|---|---|
| **CONFIRMED** | Verified by a Phase 0 audit, a user statement, the Master Plan, or a cited source checked in December 2026. |
| **ASSUMPTION** | A working premise the design depends on. It must be verified before the phase that needs it, and it is listed in §13 and in the Risks document. |
| **PROPOSED** | A recommendation in this document. It is not approved until the user approves Phase 2. |
| **UNVERIFIED** | A claim that could not be checked in Phase 2 (usually a price or a capability that changes). Verify at purchase or install time. |

The five gameplay baselines from Phase 1 (4–8 human players, 5:00 matches, +100 correct elimination, −50 NPC elimination, Seedshot as the MVP tool) remain **PROPOSED — AWAITING USER APPROVAL**. This document does not approve them and does not change any Phase 1 gameplay decision. Where this document needs a number the GDD leaves open (tick rates, snapshot rates, minimum iPhone model), it proposes one and marks it PROPOSED.

**Principle for this phase (user instruction, 25 Dec 2026): DONE > PERFECT.** This architecture is practical, not exhaustive. Known imperfections are recorded in the future-fix backlog (`Architecture-Risks-and-Open-Decisions.md` §4) and revisited when implementation or testing shows a correction is necessary — not polished now.

## 0. Executive summary

**Recommended stack (all PROPOSED until Phase 2 is approved):**

| Layer | Choice | Why, in one line |
|---|---|---|
| Engine | **Godot 4.7.x, GDScript** | Free, open-source, runs on the Linux VM headless, built-in 3D + multiplayer, iPhone export path verified in 2026 tests |
| Renderer | **Mobile renderer**, Compatibility fallback | The documented iPhone path; fallback for older devices |
| Language | **GDScript** for gameplay; Python for tooling | Avoids the.NET SDK and the experimental C#-on-iOS path |
| Backend | **Nakama (open source, self-hosted)** | Accounts, matchmaking, lobbies, storage, leaderboards; official Godot SDK; free licence (Apache 2.0) |
| Match simulation | **Headless Godot dedicated server, one process per match** | Same codebase as the client, so game logic is written once; fully authoritative |
| Match transport | **ENet (UDP)** via Godot's built-in multiplayer | Reliable + unreliable channels, no extra dependency |
| Lobby signalling | **Nakama realtime (WebSocket)** | Matchmaking tickets, party/lobby state, match assignment |
| Database | **PostgreSQL** (via Nakama) | Accounts, profiles, match history, XP, cosmetics, leaderboards |
| Hosting (MVP) | **One Hetzner Singapore VPS, CX22-class** | ~€4–8/month; Singapore is the closest Hetzner region to Dhaka; Docker Compose runs Nakama + PostgreSQL + match servers on one box |
| iOS build | **Export Xcode project on Linux, build + sign on Codemagic (free tier)** | The Mac/Xcode step cannot run on this VM; Codemagic's free personal tier gives 250 macOS M2 minutes/month |
| Publishing | **Apple Developer Program ($99/year) + TestFlight** | Required for TestFlight and the App Store |
| Version control | **GitHub** — new private repo `pigeon-game` for code; docs stay in `pigeon-game-docs` | Already connected; keeps code and design docs separate |
| 3D assets | **Blender → glTF `.glb`**; Poly Haven / Kenney CC0 with a per-asset licence register | Proven on this VM on 24 Dec 2026; free and licensed |

**What this architecture deliberately does NOT do for the MVP:** no managed backend ($600/month Heroic Cloud is rejected for now), no Kubernetes, no multi-region deployment, no kernel-level anti-cheat, no voice chat, no analytics pipeline, no custom engine. One VPS, one database, one match-server binary, one CI path. If the game grows past a few hundred concurrent players, §11 describes the scaling path — but nothing in Phase 3–6 is built for millions of players before the core game works.

**Estimated running cost for the MVP (UNVERIFIED — verify at purchase time):** ~€5–10/month for the VPS (plus €0.50/month IPv4) + $99/year Apple Developer + $0 for Codemagic within the free tier. Roughly **$15–25/month + $99/year** all-in while in development and closed testing. See §9 for the full cost tables.

**The one genuine blocker:** there is **no Mac and no Apple Developer account on record** (CONFIRMED — Phase 0; Mac ownership unconfirmed). Nothing in this architecture removes that dependency: an iPhone build cannot be produced, signed, or shipped without macOS + Xcode + an Apple Developer account. The recommended path (cloud Mac CI) works around it without buying a Mac, but it still needs the $99/year account and the certificates. See §10 and Risk R1.

## 1. Requirements the architecture must satisfy

### 1.1 Confirmed requirements (from the Master Plan and the GDD)

| # | Requirement | Source |
|---|---|---|
| RQ-1 | iPhone-first 3D online multiplayer game; touch controls; portrait/landscape menus, landscape-only matches | Master Plan §4; GDD §A.3, §J.1 |
| RQ-2 | Up to 8 human players per match, each controlling a pigeon; 24–36 AI NPC pigeons in the same match | GDD §C.1 (PROPOSED numbers) |
| RQ-3 | Correct human elimination +100, wrong NPC elimination −50 (PROPOSED); streak bonus +25 (PROPOSED) | GDD §H.1 |
| RQ-4 | Match: 30 s lobby, 15 s spawn/intro, 5:00 timer, first to 300 or highest at timer (all PROPOSED) | GDD §C.2, §C.5 |
| RQ-5 | Server-authoritative hit/elimination validation and scoring; do not trust client-reported scores | Master Plan §4.3; GDD §L.2 |
| RQ-6 | Server-side NPC simulation (or server-validated NPC state); NPC state synchronised to clients | Master Plan §4.3; GDD §G |
| RQ-7 | Latency tolerance to 150 ms, fire-moment validation with reconciliation (PROPOSED) | GDD §L.3, §N.2 row 29 |
| RQ-8 | Disconnect: 30 s reconnect grace, dormant pigeon un-targetable, removed after 30 s, "Left" cannot rank 1st, no backfill (PROPOSED) | GDD §C.7, §L.5 |
| RQ-9 | No elimination feed, no name tags/outlines/icons over human pigeons, no minimap in the MVP | GDD §D.7, §J.4, §N.3 |
| RQ-10 | MVP map "Rooftop Row": 70 m × 50 m, 3 rooftops + street, 8 spawn points, 4 seed piles, 3 water points, 12+ perches (PROPOSED) | GDD §I.1 |
| RQ-11 | Monetisation OUT of the MVP except 3 free starter tints; no store, no purchases, no ads | GDD §M.5, §N.2 row 35 |
| RQ-12 | All photos, designs, and videos in the game must be original or properly licensed; never copy the reference game's protected content | Master Plan §4.5; GDD §K.6 |
| RQ-13 | Greybox first (Phase 3), systems next, polish later; one phase at a time with user approval | Master Plan §3; approved decision |
| RQ-14 | Commits, checkpoints, and issue records in version control | Master Plan §10 |

### 1.2 Non-goals for the MVP (explicitly out of scope)

- No Android, desktop, or console release. A desktop build may be used as a **testing fallback only** (§10.6), never as a release target.
- No voice or text chat, no friends/party system beyond the lobby, no ranked mode, no spectator mode, no replays.
- No second map, no additional elimination tools, no store or live-ops.
- No analytics pipeline, no crash-reporting service, no A/B testing in the MVP. (Basic server logs only — §8.5.)
- No anti-cheat beyond server validation (§5). No client-side cheat detection, no kernel driver, no device attestation in the MVP.

### 1.3 Assumptions the architecture depends on

| # | Assumption | Why it matters | Verify by |
|---|---|---|---|
| AS-1 | A single VPS in Singapore gives playable latency from Dhaka for a 150 ms tolerance | Hosting choice (§9) | Phase 6: measure Dhaka→Singapore RTT before committing to the region |
| AS-2 | One headless Godot server process can simulate a full 8-human + 36-NPC match at 30 Hz on shared 2–4 vCPUs | Server sizing (§9, §11) | Phase 6: load-test one match on the target VPS |
| AS-3 | Godot's headless Linux editor can generate the Xcode project for the iOS build (tested shortcut, not official) | iOS pipeline (§10) | Phase 3: run the export once on this VM and confirm the `.xcodeproj` is produced |
| AS-4 | Codemagic's free personal tier (250 macOS M2 minutes/month) remains available at build time | iOS pipeline (§10) | Phase 3: create the account and confirm the free tier before relying on it |
| AS-5 | Masum's iPhone 12 Pro is available as the test device | Testing (§10) | Confirmed available (MEMORY.md) — no further check needed |
| AS-6 | The user will create the Apple Developer account ($99/year) when publishing is near | iOS pipeline (§10) | User decision; not needed before Phase 10/11 |

## 2. Game engine and programming language

### 2.1 Options compared

| Option | Cost | iPhone path | Multiplayer | Team fit (solo, GDScript/Python background) | Verdict |
|---|---|---|---|---|---|
| **Godot 4 + GDScript** | Free (MIT), no royalties | Xcode project export; build/sign needs Mac | Built-in ENet, `MultiplayerSynchronizer`/`MultiplayerSpawner`; Nakama SDK | Best: small download, Python-like language, headless Linux editor | **RECOMMENDED** |
| Godot 4 + C# | Free | iOS export experimental with many limitations; **requires macOS to export** (CONFIRMED — Godot docs) | Same engine,.NET client for Nakama | Worse: needs.NET SDK, no headless-export shortcut, larger toolchain | Rejected |
| Unity | Free tier, then revenue-based | Mature iOS export, still needs Mac + Xcode | Netcode for GameObjects / Photon / Fish-Net | Worse: larger install, C# only, heavier editor on integrated graphics, licence terms to track | Rejected |
| Unreal Engine 5 | Free, 5% royalty over $1M | Mature iOS export, still needs Mac + Xcode | Built-in replication | Worse: far heavier (disk, RAM, GPU), C++ — wrong scale for a solo first game | Rejected |
| Custom engine (C++/Rust) | Free | Full control, full cost | Build everything | Rejected: months of engine work before any game exists | Rejected |

### 2.2 Recommendation — ADR-01 (PROPOSED)

**Godot 4.7.x, GDScript.** Pin the exact patch version at Phase 3 setup time (the latest stable then; 4.7.2 was the latest stable checked 25 Dec 2026, and 4.8 was in beta — do not use a beta for the project). Rules:

- **Never upgrade the engine mid-phase.** Engine upgrades happen only between phases, with a full re-export and a smoke test.
- **Export templates must match the editor version exactly** (CONFIRMED — Godot docs and 2026 tests). Download them once per pinned version; keep a copy in the repo's tooling notes (not in git — they are ~1.3 GB).
- **Use Godot 4.6.2 or later** (4.7.x satisfies this): apps built with Xcode 27 must support UIKit scenes or they close at launch, and Godot's iOS template declares that support from 4.6.2/4.7 onward (UNVERIFIED — single 2026 guide; re-verify against the Godot release notes at setup).
- **GDScript, not C#.** C# on iOS is experimental and its export requires macOS, which removes the Linux headless-export shortcut the whole pipeline depends on (§10).

### 2.3 Renderer — ADR-02 (PROPOSED)

**Mobile renderer** (Vulkan via Metal on iPhone) as the primary renderer; **Compatibility renderer** (OpenGL) as the fallback for older devices. Consequences:

- Turn on **Import ETC2/ASTC** texture compression (required for the iOS export to succeed — CONFIRMED by 2026 export tests).
- The Mobile renderer is the documented iPhone path; the Compatibility renderer is kept as a project setting that can be switched if the minimum iPhone model needs it (see open decision OD-A-05, minimum iPhone model).
- No ray tracing, no SDFGI, no heavy post-processing in the MVP. Lighting is baked/simple; see §11 for budgets.

### 2.4 What the engine does NOT decide

Choosing Godot does **not** remove the Mac/Xcode dependency — it only moves it to the export/signing step (CONFIRMED — Phase 0 §4). It also does not choose the backend: Godot's built-in multiplayer is the transport, not the accounts/matchmaking/persistence layer (§4).

## 3. Client architecture and game systems

### 3.1 Client structure (Godot scene tree, PROPOSED)

One Godot project, two run modes: **client** (iPhone) and **dedicated server** (headless Linux, same project — §4). The project is organised so the server reuses the client scenes and scripts, with rendering and input stripped out in server mode.

```
project.godot
scenes/
  main.tscn            # Boot: decides client vs server from CLI args
  main_menu.tscn       # Menu, How to Play, settings (Phase 3: minimal)
  match.tscn           # Match root: world, players, NPCs, HUD
  pigeon_player.tscn   # Human pigeon (client-owned representation)
  pigeon_npc.tscn      # NPC pigeon (server-owned representation)
  rooftop_row.tscn     # MVP map: geometry, seed piles, perches, water points
  hud.tscn             # Score, timer, cooldown, streak, buttons (see GDD §J.4)
  menus/               # Lobby, results, pause, settings
scripts/
  autoload/            # Game, Network, Session, Settings, Audio (singletons)
  player/              # Movement, flight state machine, camera, aiming
  npc/                 # Client-side NPC interpolation + presentation only
  net/                 # Match client: snapshots, input, reconciliation
  ui/                  # HUD, menus, touch controls
  systems/             # Scoring display, streak, respawn UI, disconnect UI
  server/              # Authoritative match simulation (runs on the server only)
assets/
  models/              # .glb from Blender (pigeon, props)
  textures/            # CC0, per-asset licence in assets/ATTRIBUTION.md
  audio/               # Original sounds (Phase 8)
  fonts/               # Licensed/free fonts
tests/                 # GDScript unit + integration tests (Phase 3+)
tools/                 # setup.sh, export scripts, Blender scripts
docs/                  # Phase 2 architecture docs (mirrored to pigeon-game-docs)
```

### 3.2 Autoloads (singletons, PROPOSED)

| Autoload | Responsibility | Runs on |
|---|---|---|
| `Game` | Match state machine (menu → lobby → intro → playing → results), phase gates | Client + server |
| `Network` | Transport (ENet peer), connection lifecycle, reconnect | Client + server |
| `Session` | Nakama session token, player ID, display name | Client (server validates the token) |
| `Settings` | Hand swap, joystick size, colour-blind mode, text size, haptics, mute (GDD §J.8) | Client |
| `Audio` | Sound playback, spatial audio, mute | Client |
| `MatchSim` | Authoritative simulation: players, NPCs, hits, scores, timers | **Server only** |

Rule: **no gameplay state lives in a UI node.** UI reads state from `Game`/`MatchSim` (via the network snapshot on the client) and sends input only. This is what makes the server authoritative and the client replaceable.

### 3.3 Client systems and their authority

| System | Client does | Server decides | GDD ref |
|---|---|---|---|
| Movement (walk/scurry) | Sends input; predicts locally for responsiveness | Validates position/speed (max 2.2 / 3.8 m/s); corrects | §E.1–E.2 |
| Flight (state machine) | Sends Fly button state; predicts | Owns the state machine (§E.3 transitions 1–11); validates stamina (6 s), recharge (4 s) | §E.3 |
| Aiming / scope | Local camera + scope view; sends aim direction | Validates fire requests (range 30 m, cooldown 8 s, not airborne, not in grace) | §F.2 |
| Elimination | Plays effects on server confirmation only | Raycast, hit/miss, +100/−50, streak, respawn | §F.2.6–F.2.8, §H.1 |
| NPCs | Interpolates positions from snapshots; plays animations | Simulates all NPC behaviour (8-state machine) | §G |
| Scoring / XP display | Displays the server's numbers | Owns scores; XP = match score (§H.4) | §H |
| Timer / win | Displays the server's clock | Owns the 5:00 timer and the win condition | §C.5 |
| Disconnect | Shows reconnect UI; retries | Holds the dormant pigeon 30 s; removes after 30 s | §C.7, §L.5 |

**Client-side prediction (PROPOSED):** the client predicts its own pigeon's movement locally (input → immediate visual movement) and the server corrects it. Nothing else is predicted: other pigeons, NPCs, hits, and scores are displayed from server snapshots only. This keeps the client simple and the server authoritative. Prediction error correction is a Phase 6 tuning item, not a Phase 3 item.

### 3.4 Asset pipeline (PROPOSED)

1. **Models:** Blender → glTF 2.0 (`.glb`) → `assets/models/`. One `.blend` source + one exported `.glb` per asset, both in git. Blender is re-installed by `tools/setup.sh` at the start of each fresh VM (Phase 0 finding: system packages do not survive VM replacement).
2. **Textures:** Poly Haven / Kenney CC0 only. Every asset gets one line in `assets/ATTRIBUTION.md`: file, source URL, licence, date fetched. No asset without a licence line ships.
3. **Audio:** original recordings or properly licensed sounds only (Phase 8). No audio from the reference video.
4. **Import settings:** ETC2/ASTC on (iOS requirement, §2.3); texture sizes capped per §11 budgets; no asset over the budget enters the project without a recorded exception.

### 3.5 Configuration and save data (PROPOSED)

- **Client settings** (hand swap, joystick size, colour-blind, text size, haptics, mute): stored locally on the device (`user://settings.cfg`). No account needed to change them.
- **Player profile** (display name, XP, level, owned tints): stored server-side in Nakama storage, keyed by account. The client caches a read-only copy; the server is the source of truth.
- **No passwords in the MVP** (ADR-10). See §6.1.

## 4. Multiplayer networking model

### 4.1 The model — ADR-03 + ADR-04 (PROPOSED)

**Nakama for the meta-layer + a headless Godot dedicated server per match for the simulation.**

```
iPhone client ──WebSocket──> Nakama (accounts, matchmaking, storage, leaderboards)
       │                        │ match assignment (server address + token)
       │                        ▼
       └──── ENet (UDP) ──> Headless Godot dedicated server (one process per match)
                                │  authoritative simulation: players + NPCs + hits + scores
                                └──── reports results ──> Nakama (match history, XP, leaderboard)
```

Why two pieces instead of one:

| Question | Nakama-only (authoritative match handler) | Nakama + headless Godot server (RECOMMENDED) |
|---|---|---|
| Where does the match simulation live? | In a Nakama runtime module (Go / TypeScript / Lua) | In the same GDScript codebase as the client |
| NPC simulation | Re-implemented in Go/TS/Lua — a second implementation of the GDD §G state machine | Same code as the client; written once |
| Movement / physics | Re-implemented (no Godot physics) | Godot physics + navigation, shared with the client |
| Matchmaking, accounts, storage | Built in | Built in (Nakama still does this) |
| Operations | One service | Two services (Nakama + match servers) — more moving parts |
| Risk | **Logic drift:** two implementations of the same rules disagreeing | **Orchestration:** something must start/stop a server process per match |

The deciding factor is **logic drift**: the GDD's rules (flight state machine, hit validation, NPC behaviour, scoring) are intricate and were revised three times for contradictions. Writing them twice — once in GDScript for the client, once in Go/TypeScript for Nakama — guarantees they will disagree. One implementation, run authoritatively on the server, is the safer design for a solo developer. The extra cost is a small allocator (see §4.4).

### 4.2 Transport

| Channel | Protocol | Use |
|---|---|---|
| Client ↔ Nakama | WebSocket (+ HTTPS REST for account/storage calls) | Auth, matchmaking tickets, lobby state, match assignment, results, leaderboards |
| Client ↔ match server | **ENet (UDP)** via Godot's built-in multiplayer | Inputs, snapshots, hit requests, match events |
| Match server ↔ Nakama | HTTPS (server-to-server, with a server key) | Report match results, validate session tokens |

ENet gives reliable and unreliable channels in one peer: inputs and hit requests go reliable; snapshots go unreliable (a stale snapshot is useless — the next one replaces it). No extra networking library is needed in the MVP.

### 4.3 Tick and snapshot rates (PROPOSED — validate in Phase 6)

| Rate | Value | Notes |
|---|---|---|
| Server simulation tick | **30 Hz** | Fixed timestep; NPCs, movement, timers, and hit validation all run here |
| Client input send | **30 Hz** | Bundled with the tick; inputs are timestamped |
| Server → client snapshots | **15 Hz** | Full match state: 8 humans + up to 36 NPCs + scores + timer |
| Client interpolation | 100 ms buffer | Smooths the 15 Hz snapshots; the 150 ms latency tolerance (GDD §L.3) is the budget this must fit in |

These are proposals, not GDD requirements. If Phase 6 testing shows 15 Hz snapshots feel laggy, the first lever is the snapshot rate (15 → 20 Hz), not a redesign. Bandwidth estimate: 44 birds × ~32 bytes per bird per snapshot × 15 Hz ≈ 21 KB/s downstream per client, plus overhead — small. See §11.4 for the full budget.

### 4.4 Match lifecycle and the allocator (PROPOSED)

1. **Lobby (Nakama):** the client requests a matchmaking ticket (4–8 players). Nakama runs the 30 s countdown, one 30 s extension, cancel if still <4 (GDD §C.2).
2. **Allocation:** when a match forms, Nakama calls the **allocator** — a tiny service on the same VPS (a ~200-line script, not a platform) — which starts a headless Godot server process for the match and returns its address + a one-match token. If no capacity is free, the match waits or the lobby is told to retry; it never silently degrades to a listen server.
3. **Match (Godot server):** clients connect with the token; the server validates each token against Nakama, runs the 15 s intro, then the 5:00 match; at the end it reports results to Nakama (scores, XP, leaderboard) and exits.
4. **Cleanup:** the allocator reaps finished processes. A crashed match server ends the match ("Match interrupted", no score recorded — GDD §L.5).

**Staging (PROPOSED):** Phase 6a ships the allocator as a shell script + a fixed pool of pre-started server processes (no dynamic scaling). Dynamic allocation (start on demand) comes only when concurrent matches exceed the pool — measured, not assumed.

### 4.5 What the client never does

- Never decides a hit, a score, a timer, or a win. Never spawns or moves an NPC. Never tells another client where a pigeon is — all state flows through the server. A modified client can at most lie about its own inputs, and the server validates those (§5).

## 5. Server-authoritative gameplay and anti-cheat

### 5.1 Authority table (CONFIRMED requirement: Master Plan §4.3, GDD §L.2)

| Decision | Authority | Why |
|---|---|---|
| Player position / speed | Server validates; client predicts | Prevents teleport / speed hacks |
| Flight state + stamina | Server owns the §E.3 state machine | Prevents infinite flight |
| Fire request (valid / invalid) | Server validates: cooldown 8 s, range 30 m, grounded/perched, not scoped-grace, not airborne | Prevents fire-rate and range hacks |
| Hit / miss | Server raycast at the fire moment | Prevents aim bots from deciding hits |
| Score, streak, win | Server only | Prevents score editing |
| Timer | Server only | Prevents clock manipulation |
| NPC position / behaviour | Server simulates | Prevents NPC manipulation |
| Spawn points / respawn | Server assigns | Prevents spawn camping by position choice |
| Disconnect / dormant state | Server owns the 30 s grace | Prevents reconnect abuse |

### 5.2 Validation rules (PROPOSED — implement in Phase 6, tune in Phase 10)

- **Movement:** reject position updates implying speed above the mode cap (walk 2.2, scurry 3.8, flight 7 m/s) plus a small tolerance for network jitter (PROPOSED: +10%). Repeated violations → the server snaps the pigeon back; persistent violations → kick from the match (no score recorded).
- **Fire rate:** reject Seedshot requests more frequent than the 8 s cooldown (GDD §L.2). The cooldown is server-side; the client's radial display is cosmetic.
- **Range:** reject hits beyond 30 m. The raycast is server-side, so a client cannot claim a hit the server did not compute.
- **State:** reject fire requests while airborne, gliding, scurrying, scoped-in (0.6 s), or in spawn grace. Reject Fly presses while scoped.
- **Rate limits:** reject Seedshot requests above the cooldown and movement updates above the tick rate; log and throttle repeat offenders.
- **Session tokens:** every match connection presents a one-match token from Nakama; tokens are single-use per match and expire with the match.

### 5.3 Threat model (PROPOSED, proportionate to scale)

| Threat | Likelihood at MVP scale | Mitigation |
|---|---|---|
| Modified client reporting false scores | Low (small player base) | Server owns all scores; client reports are ignored |
| Speed / teleport hack | Low | Server-side speed validation + snap-back (§5.2) |
| Aim bot (client-side aiming aid) | Low–Medium | Server-side raycast + spread; no lock-on exists to exploit; fire validation |
| Match server DDoS / flooding | Low | Single VPS with provider-level mitigation; rate limits; no public match-server discovery (addresses come only from Nakama) |
| Account takeover | Low | No passwords in the MVP (device-ID auth); Apple Sign-In deferred to post-MVP |
| NPC / game-state manipulation | Low | Server simulates NPCs; clients receive snapshots only |
| Cheating by collusion (friends feeding eliminations) | Medium (social deduction games invite it) | Not solvable by code in the MVP; report button + server match logs for review (GDD §L.6) |

**Explicitly not built for the MVP:** kernel-level anti-cheat, client attestation, hardware bans, replay-based cheat review tooling. If cheating becomes a real problem after launch, the first step is server-log review and the report system — not a third-party anti-cheat SDK. This is a deliberate scope decision, not an oversight (see ADR-13).

## 6. Player sessions, matchmaking, and reconnect handling

### 6.1 Accounts and sessions — ADR-10 (PROPOSED)

- **MVP auth: device ID.** On first launch the client generates a random device identifier, stores it locally, and registers it with Nakama. No email, no password, no social login. This is the simplest auth that supports accounts, match history, XP, and leaderboards — and it matches the GDD, which specifies no auth method (the GDD's silence is recorded as backlog item B7, not as a decision).
- **Session:** Nakama issues a session token (expiry PROPOSED: 24 hours; refresh on launch). The match server validates the token with Nakama before admitting a client.
- **Display name:** player-chosen, changeable, non-unique (uniqueness is by account ID, never by name — names are never shown live in a match anyway, GDD §D.7).
- **Post-MVP:** Apple Sign-In (required by Apple if any third-party sign-in is ever offered; also the natural account-recovery path if the device is lost). Do not build it for the MVP.

### 6.2 Matchmaking flow (PROPOSED — implements GDD §C.2)

```
Client: Quick Play → Nakama matchmaking ticket (min 4, max 8, no skill rating in MVP)
  → 30 s countdown (player count shown, e.g. "5/8")
  → if <4 at expiry: one 30 s extension → if still <4: cancel, return to menu
  → if 4–8: Nakama forms the match → allocator starts a Godot server → clients receive address + token
  → clients connect → 15 s spawn/intro → 5:00 match → results → Nakama stores history/XP
```

- **No skill-based matchmaking in the MVP** (GDD §C.2). First-come, first-served. Skill rating is a post-MVP design question (ranked mode is post-MVP, GDD §N.3).
- **No bot backfill in the MVP** (GDD §C.2). A match that cannot fill cancels; it is never silently filled with bots.
- **Region:** one region for the MVP (Singapore — §9). Cross-region matchmaking is a post-launch question.

### 6.3 Reconnect flow (PROPOSED — implements GDD §C.7, §L.5)

1. Client disconnects (network drop, app backgrounded, crash). The server keeps the player's pigeon as **dormant**: un-targetable (raycast ignores it), no score events, no message to other players.
2. The client shows a reconnecting state and retries with its session token (PROPOSED: retry for up to 30 s, backoff 1 s → 2 s → 5 s).
3. If the client reconnects within 30 s: it rejoins the **same match**, same pigeon, same position, same score, with a fresh 3 s spawn grace.
4. If 30 s pass: the server removes the pigeon, marks the player "Left" on the results screen; their score stands but they cannot rank 1st; they may join the next match.
5. If the **server** fails (match-server process dies): the match ends for everyone, "Match interrupted", no score recorded (GDD §L.5). There is no mid-match server migration in the MVP.

### 6.4 Failure handling summary

| Failure | Behaviour | Player sees |
|---|---|---|
| Client disconnect <30 s | Dormant pigeon, rejoin same match | Reconnecting… then back in the match |
| Client disconnect >30 s | Removed, marked "Left" | Results screen with "Left" |
| Match server crash | Match ends, no score | "Match interrupted" |
| Nakama down | No new matches; in-progress matches continue to their end | Lobby unavailable message; results may be delayed |
| VPS down | Everything down | Connection error; nothing to reconnect to |

## 7. NPC simulation architecture

### 7.1 Where NPCs live — ADR-06 (PROPOSED)

**NPCs are simulated on the authoritative match server, in the same GDScript codebase as the client.** The client never simulates NPC behaviour; it interpolates NPC positions from server snapshots and plays the matching animations.

Why server-side (not client-side or deterministic lockstep):

| Option | Problem |
|---|---|
| Client-side NPCs (each client simulates its own flock) | Clients disagree about where NPCs are; a human could hide behind an NPC that does not exist on another player's screen |
| Deterministic lockstep (same seed, all clients simulate) | One desync (floating-point, timing) breaks the whole match; fragile on mobile networks |
| **Server-side simulation (RECOMMENDED)** | One truth; costs server CPU — but 36 NPCs with simple state machines are cheap (§7.3) |

### 7.2 The NPC simulation (PROPOSED)

- **State machine:** the GDD §G 8-state machine (Idle, Peck/Forage, Wander, Perch, Flee, Takeoff/Fly, Land, Startled/Scatter) runs on the server at the 30 Hz tick. Phase 3 uses the 5-state greybox subset (Idle, Peck/Forage, Wander, Perch, Startled/Scatter on foot); the full 8-state machine is Phase 5.
- **Personality seeds + ±20% timer jitter** (GDD §G.7): assigned per NPC at match start by the server's RNG. The seed is server-side only — clients never see it (seeing it would let a modified client predict NPC behaviour).
- **Replacement (§G.8):** an eliminated NPC is replaced after ~10 s by a new NPC wandering in from off-map, capped at the starting count. The replacement enters from a map edge, never by appearing in the middle of the flock (avoids a visible pop-in; the exact entry points are a Phase 5 tuning detail — backlog item B1).
- **NPC flights:** every 30–90 s per NPC on average, 5–15 m to another area (GDD §G.3). NPC flights use the same visible takeoff/landing as human flights so they read identically.

### 7.3 Cost and bandwidth (PROPOSED — verify in Phase 6)

- **CPU:** 36 NPCs × simple state machine at 30 Hz is trivial against the 8-player simulation. The server's real cost is the 8 human players' validation, not the NPCs. (ASSUMPTION AS-2 — load-test in Phase 6.)
- **Bandwidth:** NPCs are part of the 15 Hz snapshot (§4.3): 36 NPCs × ~32 bytes ≈ 1.2 KB per snapshot, ~18 KB/s per client for NPCs. Total downstream per client ≈ 21 KB/s (§4.3). At 8 players per match, one match server sends ~170 KB/s total — negligible.
- **No per-NPC RPCs.** NPC state travels only in snapshots. NPC events that need instant feedback (scatter on elimination, alarm coo) are derived client-side from the snapshot + the elimination event — they are not separate network messages.

## 8. Backend, database, and persistence

### 8.1 Backend — ADR-03, ADR-07 (PROPOSED)

**Nakama (open source, Apache 2.0) + PostgreSQL**, both run on the same VPS via Docker Compose for the MVP. Nakama provides: accounts, sessions, storage, matchmaking, leaderboards, and the realtime channel used for lobby signalling. It does **not** run the match simulation (§4.1).

### 8.2 Data model (PROPOSED)

All tables live in PostgreSQL, managed by Nakama (accounts, storage collections) plus two small application tables the match server writes via Nakama's server-to-server API.

| Data | Store | Notes |
|---|---|---|
| Account (device ID, created date) | Nakama users | No email/password in the MVP |
| Display name | Nakama users (username) | Changeable, non-unique |
| Player profile (XP, level, owned tints) | Nakama storage collection `profile` | Server is the source of truth; client cache is read-only |
| Match history (match ID, players, scores, correct/wrong counts, duration, timestamp) | Application table `match_history` | One row per finished match; written by the match server |
| Leaderboard (total score / XP, seasonal if added later) | Nakama leaderboards | MVP: one all-time leaderboard (PROPOSED — GDD does not specify; ranked is post-MVP) |
| Reports (reporter, reported, match ID, category, timestamp) | Application table `reports` | GDD §L.6; 3 categories (PROPOSED — GDD §N.2 row 34) |
| Matchmaking tickets | Nakama (in-memory) | Not persisted |

### 8.3 What is NOT stored (deliberate)

- **No per-frame telemetry, no movement logs, no chat logs** (there is no chat in the MVP). Server logs keep match start/end, eliminations (who/when, for dispute review), disconnects, and errors — retained 30 days, then rotated.
- **No payment data** (no store in the MVP). **No real names, emails, or phone numbers** (device-ID auth). This keeps the data-protection surface minimal: if there is ever a breach, there is almost nothing personal to lose.

### 8.4 Backups and migrations (PROPOSED)

- **Backups:** nightly PostgreSQL dump (`pg_dump`) to a second location (the same provider's object storage or the VM's home directory as a stopgap — PROPOSED; exact destination is a Phase 6 setup task). Retain 7 days. Test a restore once before launch; an untested backup is not a backup.
- **Migrations:** schema changes go through versioned SQL files in the game repo (`backend/migrations/`), applied in order at deploy. No manual database edits in production.

### 8.5 Observability (PROPOSED — minimal, not a platform)

- **Logs:** Nakama + match-server logs to files on the VPS, rotated daily. Match start/end, eliminations, disconnects, errors.
- **Metrics:** three numbers, checked by hand weekly in the MVP: matches played, concurrent matches at peak, server CPU/RAM. No metrics pipeline, no dashboards, no alerting service in the MVP. If the game grows, the first addition is disk/CPU alerting (provider-level), not a metrics stack.
- **No crash reporting in the MVP.** Client crashes are reported by players (TestFlight feedback) until the volume justifies a service.

## 9. Hosting and estimated operational costs

### 9.1 Options compared

| Option | MVP cost (checked Dec 2026) | Region near Dhaka | Ops burden | Verdict |
|---|---|---|---|---|
| **Hetzner Cloud VPS (Singapore)** | CX22-class ~€3.79–4.60/month + €0.50 IPv4; CX32 ~€5.08–7.60/month (sources vary; UNVERIFIED — verify at order time) | Singapore (SIN1, since 2024) | Self-managed (Docker, backups, updates) | **RECOMMENDED** |
| DigitalOcean Droplet (Singapore) | ~$6–12/month for 2–4 GB (UNVERIFIED) | Singapore | Self-managed | Fallback if Hetzner Singapore is unavailable |
| Fly.io | Pay-per-use; small VMs ~$2–7/month (UNVERIFIED) | Singapore | Container-native; less control | Fallback |
| Heroic Cloud (managed Nakama) | **$600/month minimum** (1 Nakama CPU + 1 DB CPU) | Managed (NA/EU/Asia) | None (managed) | Rejected for MVP — 60× the VPS cost for a game with no players yet |
| Photon Cloud | Free 20 CCU dev; Basic 200 CCU $8/month; Live 500 CCU $95–125/month | Global | None (managed) | Rejected — Unity-first history, Godot support only arrived in 2026, and it replaces the wrong layer (transport, not accounts/simulation) |
| AWS / GCP | Pay-per-use; small setup ~$20–50/month (UNVERIFIED) | Singapore | Highest complexity | Rejected for MVP — overkill |

### 9.2 Recommendation — ADR-08 (PROPOSED)

**One Hetzner Singapore VPS, CX22-class (2 vCPU, 4 GB RAM, 40 GB NVMe), Docker Compose running Nakama + PostgreSQL + the match-server pool + the allocator.** Rationale: cheapest credible option, Singapore is the closest Hetzner region to Dhaka, and one box keeps operations to a single machine a solo developer can actually run. The VPS is **not** chosen for scale — it is chosen so the game can exist. If it becomes the bottleneck, §11.5 describes the next step (a second, larger VPS — not a re-architecture).

**Region note (ASSUMPTION AS-1):** Singapore→Dhaka latency is UNVERIFIED. Bangkok→Singapore is 20–30 ms in published tests; Dhaka is further. Measure the real RTT from Dhaka in Phase 6 before committing to Singapore; if it is above ~80 ms, the 150 ms tolerance still holds, but the margin shrinks and the snapshot/interpolation budget (§4.3) must be re-checked.

### 9.3 Cost tables (all prices UNVERIFIED — verify at purchase time; December 2026 checks)

**Development (Phase 3–5, no public players):**

| Item | Cost |
|---|---|
| VPS (Hetzner CX22-class, Singapore) | ~€4–5/month |
| IPv4 address | ~€0.50/month |
| Domain (masum-emo.me — already owned) | $0 (registered free to 24 Dec 2027) |
| Codemagic (free tier, within 250 min/month) | $0 |
| Apple Developer Program | $0 (not needed until TestFlight) |
| **Total** | **~€5/month (~$6/month)** |

**Closed testing / first online version (Phase 6–10, tens of concurrent players):**

| Item | Cost |
|---|---|
| VPS (Hetzner CX32-class, 4 vCPU / 8 GB — if CX22 proves tight) | ~€6–8/month |
| IPv4 address | ~€0.50/month |
| Codemagic (free tier, or ~$1.90 per extra 20-minute build) | $0–10/month |
| Apple Developer Program | $99/year |
| **Total** | **~€7–9/month + $99/year (~$10–20/month equivalent)** |

**If the game grows (100+ peak CCU, hundreds of matches/day):**

| Item | Cost |
|---|---|
| Larger VPS or second VPS (match servers separated from Nakama) | ~€15–30/month |
| Managed backups / object storage | ~€2–5/month |
| Codemagic pay-as-you-go beyond the free tier | ~$10–30/month |
| Apple Developer Program | $99/year |
| **Total** | **~$40–70/month** |

**What is deliberately NOT budgeted:** Heroic Cloud ($600/month minimum) — rejected for the MVP; any managed Kubernetes, CDN, or analytics service. The architecture must earn those costs with real players first.

## 10. iOS build, testing, and publishing pipeline

### 10.1 The Mac problem, stated plainly (CONFIRMED)

An iPhone build cannot be produced, signed, or shipped without **macOS + Xcode + an Apple Developer account**. This VM has none of those and cannot get them (Xcode only runs on macOS). Masum's PC is Windows and cannot run Xcode. **Mac ownership is unconfirmed.** This is the project's single largest external dependency (Risk R1) and the only genuine architectural blocker. Everything in this section is a workaround for it — none of it removes it.

### 10.2 Pipeline options compared

| Option | Cost (checked Dec 2026) | How it works | Verdict |
|---|---|---|---|
| **Codemagic (cloud Mac CI)** | Free personal tier: **250 macOS M2 minutes/month** (cut from 500 in late 2026 — verify at signup); beyond that $0.095/min M2 | Push code → Codemagic builds the Xcode project on a Mac mini, signs with stored certificates, uploads to TestFlight | **RECOMMENDED** |
| GitHub Actions `macos-*` runners | ~$0.08/min macOS (UNVERIFIED); 2,000 free minutes/month on some plans do NOT include macOS at the same rate — verify | Same idea, inside GitHub | Fallback — more configuration, same Mac dependency |
| Borrow / rent a Mac | Mac mini day pass cited at $15/day, $59/week in a 2026 test (UNVERIFIED — do not treat as a quote) | Physical or remote Mac; Xcode by hand | Fallback for a one-off build, not a pipeline |
| Buy a used Mac mini | ~$300–600 one-off (UNVERIFIED — market price) | Own the Mac step outright | Only if the game earns it; not for the MVP |
| Skip iOS; ship on desktop/web first | $0 | Test the game where it can be built | **Testing fallback only** (§10.6) — never the release plan |

### 10.3 Recommended pipeline — ADR-09 (PROPOSED)

```
Linux VM (this VM) Codemagic (Mac mini M2)
godot --headless --export-release 1. Check out the game repo
→ writes *.xcodeproj +.pck 2. xcodebuild archive (Release)
→ commit the Xcode project? NO — 3. Sign with stored certificates
the.xcodeproj is GENERATED, 4. Upload to TestFlight
never committed; CI regenerates 5. Report back (build log + link)
it from the Godot project
```

Steps, in order:

1. **Phase 3 setup:** install Godot 4.7.x + export templates on this VM; run the iOS export once and confirm the `.xcodeproj` is produced (ASSUMPTION AS-3 — verify immediately, because the whole pipeline depends on it).
2. **Bundle ID (PROPOSED, not registered):** `me.masum-emo.pigeon`. Do not register it anywhere until Phase 2 is approved — registration is free but it should match the final title decision (OD-01, working title).
3. **Apple Developer account:** create when TestFlight testing is near (Phase 10/11), not now. Cost $99/year (CONFIRMED — Apple). The 10-character Team ID goes into the Godot export preset and into Codemagic secrets.
4. **Certificates:** Codemagic generates/stores the distribution certificate + provisioning profile (automatic signing). Certificates live in Codemagic secrets, never in git.
5. **Build trigger:** every push to `main` builds the Xcode project on Codemagic (free tier: 250 min/month ≈ 12 twenty-minute builds/month — enough for the MVP). A build that exceeds the free tier costs ~$1.90 per 20-minute build — cheap enough to pay per build rather than subscribe.
6. **TestFlight:** internal testers first (Masum's iPhone 12 Pro), then external testers (up to 10,000 — far beyond MVP needs). TestFlight builds expire after 90 days; rebuild before they lapse.
7. **App Store:** submit from Codemagic's upload; App Store review is a process step, not a technical one (review guidelines, screenshots, description — Phase 11).

### 10.4 What is built where (PROPOSED)

| Artifact | Built on | Notes |
|---|---|---|
| Greybox + logic tests | This Linux VM (headless Godot) | Phase 3–6; no Mac needed |
| Xcode project (`.xcodeproj` + `.pck`) | This Linux VM (headless export) | Generated, never committed |
| Signed `.ipa` / TestFlight build | Codemagic Mac mini | Needs Apple Developer account + certificates |
| Match server binary (headless Godot) | This Linux VM | Same project, `--headless --server` build |
| Nakama + PostgreSQL | VPS via Docker Compose | Phase 6 |

### 10.5 Testing strategy (PROPOSED)

| Level | Where | When |
|---|---|---|
| GDScript unit tests (logic: scoring, state machine, probabilities) | This VM, headless | Phase 3+ (every system as it is built) |
| Greybox playtest (movement, flight, aiming vs NPCs) | This VM (headless) + Masum's PC (Godot editor) | Phase 3 |
| iPhone device test (touch controls, performance, heat) | iPhone 12 Pro via TestFlight | Phase 10 (first device build) |
| Online match test (8 players, latency, reconnect) | VPS + TestFlight builds | Phase 6 |
| Performance test (frame rate, battery, thermals) | iPhone 12 Pro, instrumented | Phase 10 |

### 10.6 Testing fallback if no Mac access materialises

If no cloud-Mac path works at all, the game can still be **tested** as a Windows/Linux desktop build from this VM or Masum's PC (Godot exports desktop builds natively, no Mac needed). That tests gameplay, networking, and NPCs — everything except touch controls and iPhone performance. It is a fallback for development, not a release: the GDD is iPhone-first and the release target does not change. Record this fallback in the ledger if it is ever used, so a desktop test is never mistaken for an iOS release.

## 11. Performance and scalability strategy

### 11.1 Client performance budgets (PROPOSED — validate in Phase 10 on the iPhone 12 Pro)

| Budget | Target | Notes |
|---|---|---|
| Frame rate | **60 fps** sustained in a full 8-human + 36-NPC match | iPhone 12 Pro is the test device; the minimum supported model is an open decision (OD-A-05) |
| Draw calls | <150 per frame (PROPOSED) | Small map, few materials, shared pigeon mesh |
| Triangles on screen | <300k (PROPOSED) | Pigeons are low-poly; the map is boxes + props |
| Texture memory | <150 MB (PROPOSED) | ETC2/ASTC; no 4K textures in the MVP |
| Battery / heat | No thermal throttling in a 5:00 match + lobby | If throttling appears, the first lever is the frame rate (60 → 30 fps), not the art |
| App size | <200 MB download (PROPOSED) | Godot engine +.pck; the App Store cellular limit is 200 MB for over-the-air download — staying under it matters |

### 11.2 Rendering and culling (PROPOSED)

- **Mobile renderer** (§2.3); no dynamic shadows in the MVP (baked or blob shadows only); fog is cheap distance fog, not volumetric.
- **Occlusion / distance culling:** pigeons beyond the 30 m Seedshot range do not need full detail — LOD: full model <15 m, simplified model 15–30 m, billboard/impostor beyond 30 m (PROPOSED — implement in Phase 7, not Phase 3).
- **One shared pigeon mesh + material variants** (tints are material colours, not separate meshes) — this is what keeps draw calls low with 44 birds.
- **No per-pigeon shadow casting in the MVP** (PROPOSED).

### 11.3 NPC and physics cost (PROPOSED)

- NPCs use Godot's navigation + simple steering, not full pathfinding per frame. 36 NPCs at 30 Hz on the server is the design load (ASSUMPTION AS-2).
- Physics: one capsule per pigeon; the map is static geometry. No ragdoll, no cloth, no particles beyond the elimination feather poof.

### 11.4 Network budgets (PROPOSED)

- Downstream per client ≈ 21 KB/s (§4.3). Upstream per client ≈ 2 KB/s (inputs + occasional hit requests). A 5:00 match uses ~6 MB downstream per player — trivial on any connection.
- One match server sends ~170 KB/s total at 8 players. A CX22-class VPS (2 vCPU) can host several concurrent matches before CPU, not bandwidth, becomes the limit.

### 11.5 Scaling path — deliberately boring (PROPOSED)

| Stage | Trigger (measured, not guessed) | Change |
|---|---|---|
| 0 — MVP | — | One VPS: Nakama + PostgreSQL + match servers + allocator |
| 1 | One VPS CPU sustained >70% during peak, or match start latency grows | Move match servers to a second VPS (same size); Nakama + DB stay on the first |
| 2 | >50 concurrent matches | Split PostgreSQL onto its own VPS; add the dynamic allocator (§4.4) |
| 3 | >500 concurrent matches, or players outside Asia | Second region (EU or US); matchmaking becomes region-aware |
| 4 | Thousands of concurrent players | Re-evaluate: managed Nakama (Heroic Cloud) or a second region — **only with real revenue or funding** |

No stage is built before its trigger is measured. Building stage 3 for a game with no players is the overengineering this document refuses to do.

## 12. Development workflow suitable for the current Muse VM limitations

### 12.1 The VM's constraints, and what they imply (CONFIRMED — Phase 0)

| Constraint | Implication |
|---|---|
| No GPU, no display | All Godot work is headless (`--headless`, `--export`, `--quit-after`); no editor GUI on this VM. Visual checks happen on Masum's PC (Godot editor) or on the iPhone (TestFlight). |
| `~` persists; system packages do not survive VM replacement | **Nothing installed by `apt` is relied on.** Every tool install is a script in the repo (`tools/setup.sh`) that re-installs Godot, Blender, and templates from scratch on a fresh VM. |
| 7.8 GB RAM, 4 vCPUs, 146 GB free | Enough for Godot headless + Blender headless + tests. Not enough for a local Nakama + PostgreSQL + match-server stack *and* a Godot editor at once — run the backend on the VPS, not on this VM. |
| Network egress verified | Downloads (Godot ~70–125 MB, export templates ~1.3 GB, Blender via apt) are reachable. Downloads happen in Phase 3 setup, not in Phase 2. |
| No Mac, no Xcode | iOS builds go through Codemagic (§10). Never attempt an iOS build on this VM. |

### 12.2 Repository layout (PROPOSED — ADR-11)

- **New private repo `pigeon-game`** (owner emo412): the game project, the backend (Nakama config, migrations, allocator), `tools/setup.sh`, CI configs, tests. Created in Phase 3 setup, not now.
- **`pigeon-game-docs`** (this repo, already public): design + architecture docs, kept as the durable record. Phase 2 docs go under `Phase-2/`.
- **Never touch `emo412.github.io`** (reserved for the CS portfolio — CONFIRMED instruction from Phase 0/1).

### 12.3 Setup and recovery (PROPOSED)

`tools/setup.sh` (written in Phase 3 setup, not now) must, from a bare VM: install Godot 4.7.x (pinned version + checksum) and the matching export templates; install Blender via apt (+ `libegl1`/`libgl1` for headless rendering, as on 24 Dec); verify `godot --version` and `blender --version`; print a recovery report. If the VM is replaced, running this one script restores the toolchain. No manual steps, no tribal knowledge.

### 12.4 Branching, review, and definition of done (PROPOSED)

- **Branches:** `main` (always releasable for its phase) + short-lived feature branches (`feature/<name>`). No direct commits to `main` for game code; docs may commit directly when they are the deliverable (as in Phase 1/2).
- **Review:** every game-code change is reviewed in the same way Phase 1 documents were reviewed — by the user and by ChatGPT against the GDD, before merging. No silent changes to gameplay decisions (Master Plan §4.5).
- **Definition of done per phase:** the phase's deliverables exist, are inspectable, and pass their stated checks (Phase 3: greybox runs headless + on Masum's PC; Phase 6: an 8-player match completes on the VPS). A phase is not marked Completed on a claim — only on evidence.

### 12.5 Testing on the VM (PROPOSED)

- **GDScript unit tests** for pure logic (scoring, streak, flight state machine, probability helpers) — run headless on every change.
- **Headless integration tests:** boot the match scene headless, simulate inputs, assert the server's state (scores, timers, NPC counts). No display needed.
- **No GUI testing on this VM.** Visual/feel testing happens on Masum's PC and the iPhone.

## 13. Traceability — GDD sections to architecture sections

| GDD section | Architecture section |
|---|---|
| §A Identity, §B Core loop | §1, §3 |
| §C Match structure (lobby, timer, respawn) | §4.4, §6.2, §6.3 |
| §D Identification and deception | §3.3, §5 (no name tags — enforced by snapshot contents) |
| §E Movement and pigeon behaviour (§E.3 state machine) | §3.3, §4.3, §5.2 |
| §F Aiming and elimination (Seedshot) | §3.3, §5.1, §5.2 |
| §G NPC AI (8-state machine, 10-second test) | §7 |
| §H Scoring and progression (XP = match score) | §3.3, §8.2 |
| §I Maps and environments (Rooftop Row) | §3.4, §11.1 |
| §J UI/UX and iPhone controls | §3.1–3.3, §10.5 |
| §K Audio and visual direction | §3.4, §11.2 |
| §L Multiplayer and competitive integrity | §4, §5, §6 |
| §M Monetisation and live operations | §8.2 (no store in MVP), §9.3 |
| §N MVP definition (37-row inventory) | §1.1, §12.4 (phase gates) |
| §O Risks and unresolved decisions | `Architecture-Risks-and-Open-Decisions.md` |

## 14. Known limitations of this architecture

1. **Single VPS = single point of failure.** If the VPS goes down, everything is down (§6.4). Accepted for the MVP; stage 1 of §11.5 is the fix, triggered by measured need.
2. **No multi-region.** Players outside Asia will have higher latency. Accepted for the MVP; the player base is expected to start in Dhaka/Bangladesh.
3. **Allocator is a script, not a platform.** Concurrent-match capacity is a fixed pool in Phase 6a (§4.4). If matches queue, the pool grows by hand.
4. **Device-ID auth has no recovery.** Lose the device, lose the account (until Apple Sign-In arrives post-MVP). Accepted for the MVP; stated in §6.1 so it is a known trade, not a surprise.
5. **No analytics, no crash reporting.** Blind spots until volume justifies them (§8.5). Accepted for the MVP.
6. **Godot version risk.** If 4.7.x has an iOS export regression, the fallback is 4.6.2 (the UIKit-scenes floor) — verify at setup (Risk R4).

## Appendix A — References (checked 25 December 2026)

- Godot Engine, *Exporting for iOS* (docs.godotengine.org) — "You must export for iOS from a computer running macOS with Xcode installed."
- Godot 4.7.2 stable (18 Aug 2026); 4.8 in beta; Godot 4.6.2/4.7+ for Xcode 27 UIKit scenes support (2026 guide)
- Godot iOS export on Windows/Linux writes the Xcode project with the warning "`.ipa` can only be built on macOS" (2026 test, Godot 4.7.2)
- Heroic Labs / Nakama pricing: open source free (Apache 2.0); Heroic Cloud $400/Nakama CPU + $200/DB CPU/month, smallest $600/month; Godot SDK, Go/TypeScript/Lua runtime, PostgreSQL storage
- Nakama self-hosted on a VPS $10–20/month (2026 guide)
- Codemagic pricing: free personal tier 250 macOS M2 minutes/month; M2 $0.095/min, M4 $0.114/min(free tier cut from 500 — verify at signup)
- Hetzner Cloud: CX22 ~€3.79/month (2 vCPU/4 GB/40 GB NVMe), CX32 ~€5.08–7.42/month, IPv4 +€0.50/month; Singapore datacenter (SIN1) since 2024
- Photon Engine pricing: free 20 CCU dev; Basic 200 CCU $8/month; Live 500 CCU $95–125/month; PUN 2 legacy, Fusion/Quantum current
- Apple Developer Program $99/year (CONFIRMED — Phase 0 and 2026 guides)

## Appendix B — Glossary

- **Authoritative server:** the server simulates the game and decides all outcomes; clients display what the server says.
- **Dedicated server:** a headless game process with no player, no rendering — it exists only to run matches.
- **Nakama:** Heroic Labs' open-source game server (accounts, matchmaking, storage, leaderboards, realtime).
- **Allocator:** the small service/script that starts a match-server process per match and hands its address to clients.
- **Snapshot:** a periodic full-state update from the server to clients (here: 15 Hz, PROPOSED).
- **Tick:** one server simulation step (here: 30 Hz, PROPOSED).
- **CCU:** concurrently connected users.
- **TestFlight:** Apple's beta-testing service; builds expire after 90 days.
