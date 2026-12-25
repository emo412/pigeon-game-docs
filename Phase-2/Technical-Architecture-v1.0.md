# Technical Architecture — Pigeon Multiplayer Game v1.3 (Revision 2.3)

**Document:** `Technical-Architecture-v1.0.md` (filename unchanged from v1.0, per the Phase 1 revision convention; the document version is v1.3)
**Date:** 25 December 2026 — Revision 2.3 prepared 25 December 2026 and clarified the same day (LOCAL ONLY — NOT YET PUSHED — awaiting user approval)
**Phase:** Phase 2 — Technical Architecture (In Progress — awaiting user approval of Revision 2.3)
**Companion documents:** `Architecture-Decision-Records.md` (ADR-01–ADR-13), `Architecture-Risks-and-Open-Decisions.md` (risks, open decisions, future-fix backlog), `Pigeon_Game_Phase_2_Technical_Review.md` (Independent Technical Review, 25 Dec 2026 — 15 findings, verdict CHANGES REQUIRED)
**Design baseline:** `GDD-v1.0.md` (Revision 3, commit a9f046c9), `GDD-Open-Decisions.md` (OD-01–OD-27), `MVP-Scope.md` (37-row inventory)
**Source of truth:** `Pigeon_Game_Master_Project_Plan_v1.md` (v1.0)
**Evidence base:** `Phase-0-Capability-and-Environment-Audit-2026-12-25.md` (corrected 25 Dec 11:47)
**Status:** DRAFT FOR REVIEW. Phase 2 is **not** Completed. Nothing in this document is a final decision until the user approves it.

## Revision 2.1 — what changed (summary)

Revision 2.1 addresses all 15 findings (F-01–F-15) of the Independent Technical Review (25 Dec 2026). The two mandatory approval blockers are fixed: **F-01** — the hosting recommendation is re-priced from verified sources (the CX22 plan no longer exists and is not offered in Singapore; DigitalOcean Singapore is now the primary recommendation at equivalent specifications); **F-02** — the iOS pipeline is rewritten as a single Codemagic job that checks out the repo, installs the pinned Godot version, exports the Xcode project on the Mac, then builds and signs it. Also corrected: the Godot version (4.8 stable, F-10), the Team ID timing conflict (F-03), the 150 ms budget wording (F-04), and the remaining specifications and wording corrections (F-05–F-09, F-11–F-15). No gameplay decision was changed; the five baselines remain PROPOSED — AWAITING USER APPROVAL; all architecture recommendations remain PROPOSED until the user approves Phase 2. The full finding-by-finding resolution is in `Pigeon_Game_Phase_2_Revision_2.1_Report.md`.

## Revision 2.2 — what changed (summary)

Revision 2.2 corrects seven items the user raised on reviewing Revision 2.1. **Token issuer (the user's preferred design): Nakama is the sole token issuer; the allocator handles server allocation only** — the Revision 2.1 contradiction (§4.5 said the allocator returns tokens; §5.2 said Nakama mints them) is resolved in Nakama's favour, with the exact verification mechanism, identity binding, atomic single-use consumption, and replay/race handling now specified (§5.2). **ENet threat model corrected:** single-use, account-bound tokens do not prevent a stolen token from being used to impersonate its account — token theft, interception, replay, and the residual risk are now documented (§4.2, §5.3). **Lag compensation reworked** with defined one-way latency, shot time, interpolation delay, clock handling, and a 350 ms maximum rewind window (§5.2). **Arithmetic corrected:** the growth estimate is ~$68–115/month (§9.3), and the 8-player bandwidth range is ~170–680 KB/s per match (§4.3, §11.4). **Linux iOS export verification is explicitly optional** — it is not a Phase 3 gate and not an acceptance criterion; the iOS pipeline acceptance test runs on macOS (§10.3, §12.1). **Results flow specified:** who calls `GET /matches/{id}/results`, how results move from the match server to Nakama, and recovery after VPS failure or the 24-hour retry window (§4.5, §5.2, §6.4). No gameplay decision was changed; the five baselines remain PROPOSED — AWAITING USER APPROVAL; all architecture recommendations remain PROPOSED until the user approves Phase 2. The full finding-by-finding resolution is in `Pigeon_Game_Phase_2_Revision_2.2_Report.md`.

## Revision 2.3 — what changed (summary)

Revision 2.3 closes two gaps the user found on reviewing the Revision 2.2 report. **(1) Token secret provisioning:** Revision 2.2 said "one shared secret per VPS" without saying how Nakama and the match server — separate processes, and on separate hosts once the game scales — obtain the same secret. The secret is now fully specified (§5.2): out-of-band provisioning at setup time (never over the network in normal operation, never in git); each secret carries a key ID (`kid`) in the JWT header; single-VPS MVP uses one key in one key file read by both Nakama and the allocator; multiple VPSs use one secret per host, with Nakama holding the full key set and selecting by the match's `host_id` (now returned by `POST /matches`); a four-step rotation procedure with a one-hour overlap window; active-match compatibility (old-`kid` tokens stay valid until their 15-minute expiry; running matches are never interrupted; a server re-reads its key file on an unknown `kid`). **(2) Results acknowledgement:** Revision 2.2 had no defined ACK — a Nakama crash after the GET but before the database write could lose results. The protocol is now explicit (§4.5, §5.2): a GET is a delivery, not a consumption; the allocator marks the entry "delivered, awaiting ACK" and deletes it only on the explicit `POST /matches/{id}/ack`; the ACK is sent only after the PostgreSQL transaction commits; a 5-minute delivery lease returns unacknowledged entries to "pending" for re-delivery; the write is idempotent on `match_id`, so duplicate delivery can never double-count. No gameplay decision was changed; the five baselines remain PROPOSED — AWAITING USER APPROVAL; all architecture recommendations remain PROPOSED until the user approves Phase 2. The full finding-by-finding resolution is in `Pigeon_Game_Phase_2_Revision_2.3_Report.md`.

**Clarifications to Revision 2.3 (25 Dec 2026, same revision — no Revision 2.4):** at the user's request, §5.2 now specifies exactly how Nakama receives and refreshes each VPS's `kid` → secret key set (which machine generates, transfers, stores, and loads each secret; initial provisioning vs subsequent rotation; Nakama never reads remote key files), what a Nakama restart during rotation does and does not interrupt, and the PostgreSQL constraints and transaction boundary that make result, XP, and leaderboard writes exactly-once. A further correction the same day (§5.2, recorded in the report §9) fixes the emergency key-revocation procedure: removing a compromised key from disk does not revoke it in running match servers, so a host-local revocation list checked at every admission is now the enforcement mechanism. A final ordering correction the same day (§5.2, recorded in the report §10) reorders the emergency procedure — quarantine first (enforced in allocation, not merely reported), then distribute and confirm revocation, then stop Nakama minting, with unreachable hosts staying quarantined until revocation is verified. No decision changed; the five baselines remain PROPOSED — AWAITING USER APPROVAL; all architecture recommendations remain PROPOSED until the user approves Phase 2. The clarifications are recorded in `Pigeon_Game_Phase_2_Revision_2.3_Report.md` §8, §9, and §10.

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
| Engine | **Godot 4.8.x, GDScript** | Free, open-source, runs on the Linux VM headless, built-in 3D + multiplayer, iPhone export path verified in 2026 tests; 4.8 stable released 10 Dec 2026, compatibility checked against the official migration guide (§2.2) |
| Renderer | **Mobile renderer**, Compatibility fallback | The documented iPhone path; fallback for older devices |
| Language | **GDScript** for gameplay; Python for tooling | Avoids the.NET SDK and the experimental C#-on-iOS path |
| Backend | **Nakama (open source, self-hosted)** | Accounts, matchmaking, lobbies, storage, leaderboards; official Godot SDK; free licence (Apache 2.0) |
| Match simulation | **Headless Godot dedicated server, one process per match** | Same codebase as the client, so game logic is written once; fully authoritative |
| Match transport | **ENet (UDP)** via Godot's built-in multiplayer | Reliable + unreliable channels, no extra dependency |
| Lobby signalling | **Nakama realtime (WebSocket)** | Matchmaking tickets, party/lobby state, match assignment |
| Database | **PostgreSQL** (via Nakama) | Accounts, profiles, match history, XP, cosmetics, leaderboards |
| Hosting (MVP) | **One Singapore VPS — DigitalOcean Basic $24/month (4 GiB RAM, 2 vCPUs) primary; Hetzner CPX22 ~€27/month fallback** | At equivalent 2 vCPU / 4 GB specifications in Singapore, DigitalOcean is the cheapest verified option (see §9); Docker Compose runs Nakama + PostgreSQL + match servers on one box |
| iOS build | **One Codemagic job on a Mac mini M2: checkout → install pinned Godot → export Xcode project on macOS → build + sign → TestFlight (free tier)** | The Mac/Xcode step cannot run on this VM; Codemagic's free personal tier gives 250 macOS M2 minutes/month; the export now runs on the Mac, which is the official Godot path (§10.3) |
| Publishing | **Apple Developer Program ($99/year) + TestFlight** | Required for TestFlight and the App Store |
| Version control | **GitHub** — new private repo `pigeon-game` for code; docs stay in `pigeon-game-docs` | Already connected; keeps code and design docs separate |
| 3D assets | **Blender → glTF `.glb`**; Poly Haven / Kenney CC0 with a per-asset licence register | Proven on this VM on 24 Dec 2026; free and licensed |

**What this architecture deliberately does NOT do for the MVP:** no managed backend ($600/month Heroic Cloud is rejected for now), no Kubernetes, no multi-region deployment, no kernel-level anti-cheat, no voice chat, no analytics pipeline, no custom engine. One VPS, one database, one match-server binary, one CI path. If the game grows past a few hundred concurrent players, §11 describes the scaling path — but nothing in Phase 3–6 is built for millions of players before the core game works.

**Estimated running cost for the MVP (verified 25 Dec 2026 — see §9 and Appendix A for sources; re-verify at purchase time):** no VPS is needed during development (Phases 3–5, $0); closed testing and the first online version (Phase 6+) run on one Singapore VPS at **$24/month** (DigitalOcean Basic, 4 GiB RAM / 2 vCPUs, IPv4 included) or ~€27/month (Hetzner CPX22 + €0.50 IPv4) + $99/year Apple Developer + $0 for Codemagic within the free tier. Roughly **$24/month + $99/year (~$32/month equivalent)** all-in while in closed testing. See §9 for the full cost tables and the equivalent-specification comparison.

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
| AS-3 | Godot's headless Linux editor can generate the Xcode project for the iOS build (tested shortcut, not official) | iOS pipeline verification only (§10) | Phase 3: optionally run the export once on this VM and confirm the `.xcodeproj` is produced. **Explicitly optional — not a Phase 3 gate and not an acceptance criterion** (Revision 2.2). **The pipeline does not depend on it:** Codemagic exports on macOS, which is the official Godot path (Godot Docs, "Exporting for iOS": "You must export for iOS from a computer running macOS with Xcode installed"). The Linux export is a local verification step only, and may be skipped entirely. |
| AS-4 | Codemagic's free personal tier (250 macOS M2 minutes/month) remains available at build time | iOS pipeline (§10) | Phase 3: create the account and confirm the free tier before relying on it. Verified 25 Dec 2026 from the official Codemagic pricing page (codemagic.io/pricing). |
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

**Godot 4.8.x, GDScript.** Pin the exact patch version at Phase 3 setup time (the latest 4.8 patch then; check for a 4.8.1 maintenance release at setup — do not use a beta for the project). **Version facts corrected in Revision 2.1:** Godot 4.8 stable was released on 10 December 2026 (Godot's official release page and the 4.8-stable release on GitHub, godotengine/godot; verified 25 Dec 2026). The v1.0 claim that 4.7.2 was the latest stable and 4.8 was in beta was wrong. **Compatibility checked before recommending the pin (25 Dec 2026, official "Upgrading from Godot 4.7 to Godot 4.8" migration guide, docs.godotengine.org):** the guide states "For most games and apps made with 4.7 it should be relatively safe to migrate to 4.8." For a new GDScript project the relevant breaking changes are small: `Image.compress()` swaps its `astc_format` argument for a `profile` argument (check any tooling that calls it — the ETC2/ASTC *import setting* itself is unaffected); `Node3D._enter_world()` / `_exit_world()` are removed (use the matching notifications instead); a class may no longer extend a class nested inside itself; string literals used as comments now warn. C# now requires .NET 10 — not applicable (this project is GDScript). No iOS-export breaking change is listed in the migration guide. Rules:

- **Never upgrade the engine mid-phase.** Engine upgrades happen only between phases, with a full re-export and a smoke test.
- **Export templates must match the editor version exactly** (CONFIRMED — Godot docs and 2026 tests). Download them once per pinned version; keep a copy in the repo's tooling notes (not in git — they are ~1.3 GB).
- **Use Godot 4.8.x** (4.6.2 is the UIKit-scenes floor: apps built with Xcode 27 must support UIKit scenes or they close at launch, and Godot's iOS template declares that support from 4.6.2 onward; 4.8 supersedes it. Re-verify against the 4.8 release notes at setup — no iOS-export breaking change is listed in the 4.8 migration guide).
- **GDScript, not C#.** C# on iOS is experimental and its export requires macOS.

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

The deciding factor is **logic drift**: the GDD's rules (flight state machine, hit validation, NPC behaviour, scoring) are intricate and were revised three times for contradictions. Writing them twice — once in GDScript for the client, once in Go/TypeScript for Nakama — guarantees they will disagree. One implementation, run authoritatively on the server, is the safer design for a solo developer. The extra cost is a small allocator service (see §4.4/§4.5). **Nakama-side code is written in Go** (see §4.5): the Go runtime is required for the FleetManager pattern the allocator uses, and Go is Nakama's primary runtime.

### 4.2 Transport

| Channel | Protocol | Use |
|---|---|---|
| Client ↔ Nakama | WebSocket (+ HTTPS REST for account/storage calls) | Auth, matchmaking tickets, lobby state, match assignment, results, leaderboards |
| Client ↔ match server | **ENet (UDP)** via Godot's built-in multiplayer | Inputs, snapshots, hit requests, match events |
| Match server → allocator | HTTP on the VPS (shared-secret header) | Deliver match results (§4.5) |
| Nakama → allocator | HTTP on the VPS (shared-secret header) | Pull match results (§4.5) |

ENet gives reliable and unreliable channels in one peer: inputs and hit requests go reliable; snapshots go unreliable (a stale snapshot is useless — the next one replaces it). No extra networking library is needed in the MVP.

**ENet traffic is unencrypted** (ENet provides no TLS/DTLS). This is accepted for the MVP: there is no payment data and no personal data in match traffic. **Correction to Revision 2.1:** the claim that single-use, account-bound tokens prevent impersonation was wrong. A match token is delivered to the client over TLS (Nakama) but is presented to the match server over unencrypted ENet; a token captured on the path can be replayed within its 15-minute window to join the match **as the token's account** — single-use limits this to a race (whoever presents the token first wins), it does not prevent it. The full treatment — token theft, interception, replay, and the residual risk — is in the threat model (§5.3). DTLS/encryption is a post-MVP option if warranted — not a Phase 6 item.

### 4.3 Tick and snapshot rates (PROPOSED — validate in Phase 6)

| Rate | Value | Notes |
|---|---|---|
| Server simulation tick | **30 Hz** | Fixed timestep; NPCs, movement, timers, and hit validation all run here |
| Client input send | **30 Hz** | Bundled with the tick; inputs are timestamped |
| Server → client snapshots | **15 Hz** | Full match state: 8 humans + up to 36 NPCs + scores + timer |
| Client interpolation | 100 ms buffer | Smooths the 15 Hz snapshots |

**The 150 ms figure (GDD §L.3) is the network round-trip-time tolerance for hit validation, not a snapshot budget.** Positions shown to a client are ~150–175 ms stale at that RTT budget: one-way latency of ~50–75 ms (half the 100–150 ms RTT) plus the 100 ms interpolation buffer — the snapshot interval (66.7 ms) does not add to this, because the buffer exists precisely so two snapshots are available to interpolate between. That is acceptable: at 7 m/s a pigeon moves ~1.2 m in that time, and what makes hits fair is the server-side raycast with lag compensation (§5.2), not snapshot freshness. The v1.0 wording that the interpolation buffer "fits in" the 150 ms tolerance was wrong and is corrected here. **Correction to Revision 2.1:** the "~200–250 ms stale" figure double-counted (it added the snapshot interval, the buffer, and the full RTT); the derivation above replaces it.

**Snapshot contents (PROPOSED):** full match state keyed by **opaque per-match player IDs** — a random ID assigned to each player for one match only, rotated every match. Snapshots carry positions, rotations, states, scores, and the timer. They **never** carry account IDs, device IDs, or display names. Identity hiding (GDD §D.7) is enforced at the wire level: the server holds the mapping from per-match ID to account, and names appear only in the post-match results payload. A modified client can therefore learn scores and positions, but cannot map them to real players mid-match.

These are proposals, not GDD requirements. If Phase 6 testing shows 15 Hz snapshots feel laggy, the first lever is the snapshot rate (15 → 20 Hz), not a redesign. Bandwidth estimate: 44 birds × ~32 bytes per bird per snapshot × 15 Hz ≈ 21 KB/s downstream per client is a **lower bound** (packed records; Godot's `MultiplayerSynchronizer` adds per-property and envelope overhead — real downstream is likely 2–4×, i.e. ~21–85 KB/s per client). **Per match (8 clients) that is ~170–680 KB/s: 170 KB/s is the lower bound, not the upper estimate.** **Correction to Revision 2.1:** §11.4 called ~170 KB/s the "upper estimate"; it is the 1× lower bound — the range with 2–4× overhead is ~170–680 KB/s per match. Re-measure in Phase 6; do not treat 21 KB/s as the budget. See §11.4 for the full budget.

### 4.4 Match lifecycle and the allocator (PROPOSED)

1. **Lobby (Nakama):** the client requests a matchmaking ticket (4–8 players). Nakama runs the 30 s countdown, one 30 s extension, cancel if still <4 (GDD §C.2).
2. **Allocation:** when a match forms, the Nakama matchmaker matched hook (server runtime code — see §4.5) calls the **allocator** over HTTP: `POST /matches` with the matched account IDs. The allocator starts a headless Godot server process for the match and returns its host ID, address, and UDP port **only — it returns no tokens** (Revision 2.2: Nakama is the sole token issuer; the allocator handles server allocation only). The hook then mints one single-use match token per player (§5.2), using the secret for the match's host (selected by `host_id`), and sends each matched player a notification with their address, port, and token (the NotifyConnectionInfo pattern used by Nakama's fleet-manager integrations). If allocation fails, no token is minted — a token never points at a server that does not exist. If no capacity is free, the match waits or the lobby is told to retry; it never silently degrades to a listen server. **Correction to v1.0:** Nakama has no built-in outbound call to an external allocator — the matched hook is custom runtime code that calls the allocator; nothing in Nakama does this by itself.
3. **Match (Godot server):** clients connect with the token; the server verifies each token (§5.2), runs the 15 s intro, then the 5:00 match; at the end it reports results to the **allocator** (`POST /matches/{id}/results`), which holds them for Nakama to pull (§4.5, §5.2), and exits. If the allocator is unreachable at match end, the match server spools the results locally and retries (§5.2); results are never silently dropped within the 24-hour window.
4. **Cleanup:** the allocator reaps finished processes. A crashed match server ends the match ("Match interrupted", no score recorded — GDD §L.5).

**Staging (PROPOSED):** Phase 6a ships the allocator as a small HTTP service + a fixed pool of pre-started server processes (no dynamic scaling). Dynamic allocation (start on demand) comes only when concurrent matches exceed the pool — measured, not assumed.

### 4.5 Nakama runtime and the allocator API (PROPOSED)

**Runtime language: Go.** Nakama-side code (matchmaking hooks, token minting, match creation) is written in Go. Go is Nakama's primary runtime, and the FleetManager pattern the allocator uses is a Go-runtime interface: the existing fleet-manager integrations (Gameye, Edgegap) are Go plugins, and the matchmaker matched hook is registered in the Go module (`initializer.RegisterMatchmakerMatched`). TypeScript and Lua runtimes do not expose the FleetManager interface. A Go plugin must be built with the same Nakama version that loads it (pinned in Phase 6 setup).

**Allocator API (PROPOSED — the contract; implementation in Phase 6):** the allocator is a small HTTP service on the same VPS (not a script), protected by a shared-secret header known only to the Nakama runtime and the allocator (stored in the VPS environment, never in git). (This API secret is separate from the match-token signing secret — see §5.2.)

| Endpoint | Purpose |
|---|---|
| `POST /matches` `{account_ids: [...]}` | Start a match server; returns `{match_id, host_id, address, port}` — **no tokens** (Revision 2.2: Nakama is the sole token issuer; the allocator allocates servers only). `host_id` tells Nakama which token-signing key to use (§5.2). |
| `POST /matches/{id}/results` `{results}` | Match server delivers the finished match's results; the allocator stores them (memory + disk spool) and acknowledges receipt |
| `POST /matches/{id}/ack` | **Nakama confirms the results were written to durable storage** — sent only after the PostgreSQL transaction commits (Revision 2.3); the allocator then deletes the spool entry |
| `GET /health` | Allocator + pool status (free/busy processes); includes the quarantine set and revocation-file readability; used by the matchmaker hook to decide whether to wait or retry |
| `DELETE /matches/{id}` | Reap a finished or crashed match server; frees its port |
| `POST /hosts/{host_id}/quarantine` | Provisioning script marks a host quarantined (emergency procedure, §5.2); the allocator stops assigning new matches to that host, enforced in allocation — the quarantine set is stored on disk and reloaded at allocator startup |
| `POST /hosts/{host_id}/unquarantine` | Provisioning script returns a host to service, only after revocation is verified on it and the host has been re-keyed (§5.2); the allocator resumes assigning new matches there |
| `GET /matches/{id}/results` | **Nakama** pulls spooled match results — a delivery, not a consumption (see the results flow below); returns the stored results while the spool entry exists (pending or delivered-awaiting-ACK), or 404 only after the ACK deletes it |

**Results flow (PROPOSED — reworked in Revision 2.3, explicit acknowledgement):** the match server, not Nakama, is the source of results. At match end the match server `POST`s the result payload (match ID, per-player scores, eliminations, XP, winner) to the allocator, which stores it in memory and on disk and acknowledges receipt. **Nakama pulls the results** — two triggers: (1) a client requests its match results through Nakama (RPC `get_match_results`), which calls `GET /matches/{id}/results`; (2) a Nakama background job sweeps finished matches every 60 s and pulls any uncollected results, so results land in Nakama storage even if no client asks. **A GET is a delivery, not a consumption.** When the allocator delivers results it marks the entry "delivered, awaiting ACK" with a timestamp and keeps the spool; it deletes the entry only when Nakama sends the explicit acknowledgement, `POST /matches/{id}/ack`. **The ACK is sent only after the durable write succeeds:** Nakama writes the results to PostgreSQL in a single transaction (match record + per-player scores, XP, and history) and sends the ACK only after that transaction commits. **Crash cases:** if Nakama crashes after the GET but before the write commits, no ACK is sent — after a 5-minute delivery lease the entry returns to "pending" and the next sweep or client RPC re-delivers the same results. If Nakama crashes after the write commits but before the ACK is sent (or the ACK is lost in transit), the same re-delivery happens — and the write is idempotent on `match_id` (a conditional insert that first checks for an existing record for that match, e.g. `INSERT ... ON CONFLICT DO NOTHING`), so a duplicate delivery can never double-count a match: the second write is a no-op and the ACK is then sent. The exact constraints and transaction boundary — unique `(match_id, player_id)` result rows, aggregates updated only for rows the insert actually added, all inside one transaction — are defined in §5.2. If the allocator is unreachable at match end, the match server spools locally and retries with backoff (1 s, 5 s, 30 s, then every 5 minutes for up to 24 hours, §5.2). **Recovery limits (stated plainly):** the allocator's disk spool survives an allocator process restart on the same VPS, but not the loss of the VPS itself — if the VPS fails before results reach Nakama, the results of in-flight matches are unrecoverable (those matches end as "Match interrupted", no score recorded). Results already stored in Nakama are unaffected by any VPS failure. After the 24-hour retry window the allocator marks the match "results expired", drops the spool, and logs it; Nakama never receives those results and no points are awarded for that match. This is an accepted MVP limitation, not a silent loss — the expiry is logged and visible in the allocator's health output.

**Match-server ports (PROPOSED):** each pre-started match-server process in the Phase 6a pool listens on its own UDP port (e.g. 31000 + pool index). The VPS firewall allows only the pool's port range, and only from any client address (players connect directly to the public VPS — no NAT traversal is needed, since clients connect to a public server, not to each other). Port-to-process mapping lives in the allocator, not in client code.

### 4.5 What the client never does

- Never decides a hit, a score, a timer, or a win. Never spawns or moves an NPC. Never tells another client where a pigeon is — all state flows through the server. A modified client can at most lie about its own inputs, and the server validates those (§5).

## 5. Server-authoritative gameplay and anti-cheat

### 5.1 Authority table (CONFIRMED requirement: Master Plan §4.3, GDD §L.2)

| Decision | Authority | Why |
|---|---|---|
| Player position / speed | Server validates; client predicts | Prevents teleport / speed hacks |
| Flight state + stamina | Server owns the §E.3 state machine | Prevents infinite flight |
| Fire request (valid / invalid) | Server validates: cooldown 8 s, range 30 m, grounded/perched, not scoped-grace, not airborne | Prevents fire-rate and range hacks |
| Hit / miss | Server raycast at the fire moment, against positions rewound by lag compensation (§5.2) | Prevents aim bots from deciding hits |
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
- **Session tokens:** every match connection presents a one-match token from Nakama; tokens are single-use per match and expire 15 minutes after minting (§5.2, Match tokens).

**Lag compensation (PROPOSED — reworked in Revision 2.2):** the server retains ~500 ms of position history for every bird (sampled at the 30 Hz tick). Definitions, each used below: **one-way latency** is half the shooter's measured round-trip time (RTT/2), assuming a symmetric path — the asymmetry error is bounded by |up − down| and is small relative to the rewind cap; **shot time** is the moment the player fired, in server time — the server computes it as the fire packet's receipt time minus the one-way latency (up leg), because client clocks are never trusted (see clock handling); **interpolation delay** is the client's 100 ms interpolation buffer (§4.3) — the displayed state is held back one buffer so two snapshots exist to interpolate between.

On a fire request the server computes the rewind target as follows. The shooter aimed at the world as they saw it when they fired: the displayed state at shot time is the server state from one down-leg plus one interpolation buffer earlier, i.e. `shot_time − one_way − 100 ms`. The shot time itself is `receipt_time − one_way` (the up leg). So the rewind target is `receipt_time − one_way (up) − one_way (down) − 100 ms` = **`receipt_time − RTT − 100 ms`**. The full RTT appears here with justification — one leg each way (the command travelled up, the state the shooter aimed at travelled down) — plus the interpolation buffer; it is not added as an unexplained constant. The server rewinds **all** birds (shooter included) to that target time and raycasts from the shooter's rewound position along the aim direction carried in the fire packet. **Maximum rewind window: 350 ms.** If the computed rewind exceeds 350 ms it is clamped to 350 ms (the shooter at very high latency shoots against slightly less-rewound targets, rather than against stale history); the rewind is never negative. The 500 ms of retained history always covers the 350 ms cap. **Clock handling:** the server uses only its own monotonic clock for all timestamps; RTT is measured per connection by ENet (built-in round-trip measurement, smoothed with an exponential moving average); fire packets carry a client sequence number for deduplication, never a timestamp — a client cannot influence the rewind by lying about its clock. This is what "fire-moment validation with reconciliation" (GDD §L.3) means in code. Validate the feel in Phase 6 playtests; the 350 ms cap is a tuning value, not a requirement. **Correction to Revision 2.1:** the old formula (RTT + half the snapshot interval, 33 ms) added the full RTT without justifying its two legs and used half an interval where the interpolation buffer is a full 100 ms.

**Match tokens (PROPOSED — reworked in Revision 2.2; the issuer contradiction is resolved):** **Nakama is the sole token issuer. The allocator never mints, returns, or sees tokens — it handles server allocation only** (§4.4, §4.5). When a match forms and allocation has succeeded, a Nakama runtime RPC mints one token per player. The token is a **signed JWT (HS256, HMAC-SHA256)** with these claims: `sub` = account ID, `match_id`, `jti` = a random unique token ID, `iat`, `exp` = `iat` + 15 minutes. (Nakama session tokens are JWTs — Heroic Labs client SDK documentation: "When authenticated the server responds with an auth token (JWT)" — the match token follows the same pattern.) **Minting order:** allocation first, then minting — a token is never minted for a server that does not exist; if minting fails, the allocation is released (`DELETE /matches/{id}`).

**Exact verification mechanism (fixed here, not a Phase 6 detail):** the match server verifies the token locally at connect time, with no round-trip to Nakama: (1) the HMAC signature is valid under the shared secret; (2) `exp` has not passed; (3) `match_id` equals this match's ID; (4) `jti` is not in the consumed set; (5) the `jti` is then **atomically marked consumed** — a single mutex-protected check-and-mark in the connection handler. A local mutex is sufficient because one match-server process serves one match: there is no distributed state to coordinate. **Identity binding:** the account ID is taken from the token's `sub` claim only — never from anything the client asserts; a connection whose claimed account differs from the token's account is rejected. **Secret provisioning and key management (reworked in Revision 2.3; distribution clarified 25 Dec 2026):** the HS256 secret is never transmitted over the network between hosts in normal operation — it is provisioned out-of-band, by the provisioning script, and never appears in git, in any API call, or in any client payload. Each secret has a **key ID (`kid`)**, carried in the JWT header; the token's `kid` tells the verifier which secret to use. **Which machine does what:** each secret is **generated on the host that will use it** (by the provisioning script over SSH, e.g. `openssl rand -hex 32`); it is **stored** in that host's key file (`/etc/pigeon/match-token-keys`, mode 0600, owned by the service user) and in Nakama's key-set file on VPS1 (`/etc/pigeon/nakama-token-keys`, mode 0600, a map of `kid` → secret); it is **transferred** between the two machines only by the provisioning script, run by the operator from a trusted machine (not from either VPS), over SSH — the script holds the secret in memory only and never writes it to a file on the operator machine; it is **loaded** by Nakama at startup from its own local key-set file (exposed to the Nakama service as the `MATCH_TOKEN_KEYS` environment variable) and by each match server from its own host's key file (injected into the process environment by the allocator at start time). **Nakama never reads a remote VPS's key file** — it reads only its own key-set file on VPS1. **Initial provisioning (new VPS):** (1) the provisioning script connects to the new VPS over SSH and generates a fresh secret with a new `kid` on that host, writing it to the host's key file; (2) over the same SSH session the script reads the secret back and writes it into Nakama's key-set file on VPS1; (3) the script restarts Nakama on VPS1 so it loads the updated key set; (4) match servers on the new VPS read their host's key file at start time (via the allocator). **Single VPS (MVP, §11.5 stage 0):** one secret, `kid` `k1`; the host key file and the Nakama key-set file are on the same host and hold the same single key. **Multiple VPS (scaling stage 1 and beyond):** each VPS has its own secret with its own `kid`, generated on that host at provisioning; the provisioning script copies each new `kid` → secret into Nakama's key-set file on VPS1, and Nakama picks the secret by the match's host when minting — the allocator returns a `host_id` with the address and port (§4.5), so Nakama always knows which key to use. A match server holds only its own host's keys, never another host's. **Key rotation (later, distinct from initial provisioning):** (1) generate a new secret with a new `kid` on the host and add it to that host's key file, keeping the old key; (2) the provisioning script copies the new `kid` → secret into Nakama's key-set file on VPS1 and restarts Nakama (see the restart note below); (3) from that moment Nakama mints only with the new `kid`; (4) after one hour — longer than any token's 15-minute lifetime — remove the old key from the host's key file and from Nakama's key-set file (the removal takes effect in Nakama's memory at the next restart; no separate restart is needed for the removal, because Nakama mints only with the new `kid` and never verifies tokens). If a secret is suspected compromised, skip the one-hour wait and follow the emergency procedure below — removing the key from the disk files and restarting Nakama does **not** by itself revoke it in match servers that are already running (see below). **Active-match compatibility:** tokens minted before rotation (old `kid`) remain valid until their 15-minute expiry, because match servers retain the previous key until the rotation window ends; running matches are never interrupted by rotation (their players already presented tokens at admission, and replacement tokens minted with the new `kid` verify because the server has both keys during the window). A match server that receives a token whose `kid` is not in its in-memory key set re-reads its key file once and retries before rejecting — so a server started before a rotation still verifies new-`kid` tokens without a restart. No rotation step requires restarting a running match server. **Nakama restart during rotation:** match-server processes keep running and established game sessions stay active — in-progress matches are unaffected, because match servers verify tokens locally and results are held at the allocator (§6.4). Nakama-dependent services are briefly unavailable during the restart: matchmaking (no new matches can form), RPC calls (including `get_match_results`), and session handling (new sign-ins and token refreshes fail until Nakama is back). The interruption lasts only as long as the restart (seconds to a minute, unmeasured) — no zero-interruption claim is made here.

**Emergency key compromise (revised 25 Dec 2026 — in-memory revocation; ordering corrected 25 Dec 2026):** normal rotation (above) assumes the old secret is not compromised, so it needs no revocation. A suspected compromise is different. The earlier procedure stopped Nakama minting first and distributed revocation second — but during that interval, already-running match servers still hold the compromised key in memory and can accept forged tokens (an attacker holding the secret does not need Nakama to mint for them). The corrected order is: (1) **Quarantine the affected host(s) first:** the provisioning script calls the allocator (`POST /hosts/{host_id}/quarantine`, §4.5) and the allocator **stops assigning new matches to those hosts** — this is enforced in allocation, not merely reported as unhealthy status: a quarantined host receives no new match-server processes and no new allocations, and the quarantine set is stored on disk and reloaded at allocator startup so it survives an allocator restart. In the single-VPS MVP this means no new matches can form anywhere until the host is returned to service. (2) **Distribute revocation and confirm it:** the provisioning script writes the compromised `kid` into the host-local revocation file (`/etc/pigeon/revoked-kids`, mode 0600) on every reachable VPS that holds that key, removes the key from each host's key file so no new server loads it, and **confirms the write by reading the file back** and verifying the `kid` is present. **Every match server checks the revocation file at every token admission, before signature verification:** if the token's `kid` is listed, the admission is rejected, even though the key is still in the server's memory. If the revocation file cannot be read, the admission is rejected and the failure is logged (fail closed); the allocator's health output reports whether the file is readable, and a host whose file is unreadable is marked unhealthy and receives no new matches. If the revocation file cannot be written, or the write cannot be confirmed, on a host the script can reach, terminate all match-server processes on that host and mark their matches "Match interrupted" — revocation is then guaranteed because the servers are dead. (3) **Stop minting only after reachable hosts enforce revocation:** remove the compromised `kid` from Nakama's key-set file on VPS1 and restart Nakama; from that moment Nakama mints no tokens with that `kid`. (4) **Unreachable hosts stay quarantined:** a host that cannot be reached over SSH remains quarantined, and the exposure on it is bounded by the remaining lifetime of in-progress matches (a match lasts at most ~6 minutes: 30 s lobby + 15 s intro + 5:00 timer), with no new matches allocated there. When connectivity returns, apply revocation to that host, confirm the write by reading the file back, and only then proceed. **No host is returned to service until revocation is verified on it** — the provisioning script calls the allocator (`POST /hosts/{host_id}/unquarantine`, §4.5) only after the revocation file on that host is confirmed to contain the `kid` AND the host has been re-keyed under the normal rotation procedure (new `kid`, distributed to Nakama's key set); until then, no match-server process is started on that host and no new match is allocated to it. **This ordering does not eliminate the unreachable-host exposure:** a host that cannot be reached cannot have its revocation enforced, so in-progress matches there continue with the compromised key in memory until they end — the bound is the ~6-minute match lifetime, and it is recorded here as a residual, not claimed as solved. **What happens to each class:** already-admitted players keep playing until the match ends — revocation blocks new admissions, it does not eject anyone, so a player admitted with a forged token before revocation also keeps playing until that match ends (the match ends within ~6 minutes; the `kid` is never reused, so the revocation entry in the file is permanent and the compromised key can never admit anyone again once the file is in place); new admissions presenting a token with a revoked `kid` are rejected on every host where the revocation file was updated; reconnects presenting a revoked-`kid` token are rejected (the player cannot rejoin; the 30 s grace rule applies as usual); replacement tokens are minted by Nakama only with the new `kid`, so they are unaffected and verify normally. **The revocation list is for compromise only** — normal rotation writes no revocation entry and interrupts no match.

**Single-use consumption and replay/race handling:** consumption happens at admission — after the ENet handshake completes, in the same atomic step as admitting the peer — so a handshake that drops before admission does not burn the token. A replayed token (same `jti`, presented again) is rejected because its `jti` is already consumed. Two simultaneous presentations of the same token race on the mutex: exactly one wins admission, the other is rejected with "token already used". A token presented after its 15-minute expiry is rejected, as is a token for a different match. A rejected player must request a fresh token from Nakama; Nakama mints a replacement for the same (account, match) only while the match is in lobby/intro or within the player's 30 s reconnect window (§6.3), and the match server accepts any unconsumed valid token for that account and match — `jti` uniqueness is what prevents double admission, not a one-token-per-player rule. **Correction to Revision 2.1:** §4.5 said the allocator returns tokens while §5.2 said Nakama mints them, and the verification was left as "JWT or server-to-server API — a Phase 6 detail". Both are resolved here: one issuer (Nakama), one mechanism (local HMAC verification + atomic `jti` consumption).

**Match-result reporting (PROPOSED — reworked in Revision 2.3, explicit acknowledgement):** the match server writes results to the **allocator** at match end (`POST /matches/{id}/results`, §4.5) — not directly to Nakama. The allocator stores them (memory + disk spool) and acknowledges receipt. **Nakama pulls the results** via `GET /matches/{id}/results`, triggered by a client requesting its results (RPC `get_match_results`) or by a Nakama background job sweeping finished matches every 60 s. **A GET is a delivery, not a consumption:** the allocator marks the entry "delivered, awaiting ACK" and keeps the spool until Nakama sends the explicit acknowledgement (`POST /matches/{id}/ack`, §4.5) — and the ACK is sent **only after the durable write succeeds** (the PostgreSQL transaction for the match record + per-player scores, XP, and history has committed). If Nakama crashes after the GET but before the commit, no ACK is sent; after a 5-minute delivery lease the entry returns to "pending" and is re-delivered by the next sweep or client RPC. If Nakama crashes after the commit but before the ACK (or the ACK is lost), the same re-delivery happens — and the write is idempotent on `match_id` (a conditional insert that first checks for an existing record for that match), so a duplicate delivery can never double-count it: the second write is a no-op and the ACK is then sent. If the allocator is unreachable at match end, the match server spools the results to local disk on the VPS and retries with backoff (1 s, 5 s, 30 s, then every 5 minutes for up to 24 hours) until the allocator acknowledges them. A match whose results are still spooling is visible in the allocator's health output (§4.5). **After the 24-hour window** the spool is dropped and the match is marked "results expired" (logged, visible in health output); Nakama never receives those results and no points are awarded for that match. **If the VPS fails** before results reach Nakama, the results of in-flight matches are unrecoverable (see §4.5); results already stored in Nakama are unaffected. Within the window, results are never silently dropped — expiry and loss are logged events, not silent ones.

**Database idempotency (clarified 25 Dec 2026):** the durable write is one PostgreSQL transaction per delivery, and duplicate delivery can never double-count XP or leaderboard totals. The schema (PROPOSED, Phase 6) is: `matches (match_id TEXT PRIMARY KEY, ...)` — one row per match; `match_player_results (match_id TEXT NOT NULL, player_id TEXT NOT NULL, score INTEGER NOT NULL, eliminations INTEGER NOT NULL, xp_earned INTEGER NOT NULL, PRIMARY KEY (match_id, player_id))` — one row per player per match, so the pair `(match_id, player_id)` is unique by constraint. XP and leaderboard totals live only in aggregate tables (player totals, leaderboard entries); they are never written by any other path. **Transaction boundary:** the delivery transaction does, in order, (1) insert the match row and the per-player result rows with `INSERT ... ON CONFLICT DO NOTHING`, using `RETURNING` to learn which rows were actually inserted; (2) update the aggregates **only for the rows the `RETURNING` set contains** — e.g. `total_xp = total_xp + xp_earned` and the leaderboard increments, joined against the `RETURNING` set in the same transaction (a CTE: `WITH inserted AS (INSERT ... ON CONFLICT DO NOTHING RETURNING ...) UPDATE ... FROM inserted`); (3) commit. **Under repeated delivery:** the second delivery's inserts conflict on the primary key and insert zero rows, so `RETURNING` is empty, the aggregate updates touch zero rows, and the commit changes nothing — XP and leaderboard totals move exactly once, on the first delivery that commits. If the transaction fails or rolls back (including a Nakama crash mid-transaction), nothing is persisted and no ACK is sent, so the next delivery retries the whole transaction. The ACK (`POST /matches/{id}/ack`) is sent only after this transaction commits — never before, and never for a rolled-back write.

### 5.3 Threat model (PROPOSED, proportionate to scale)

| Threat | Likelihood at MVP scale | Mitigation |
|---|---|---|
| Modified client reporting false scores | Low (small player base) | Server owns all scores; client reports are ignored |
| Speed / teleport hack | Low | Server-side speed validation + snap-back (§5.2) |
| Aim bot (client-side aiming aid) | Low–Medium | Server-side raycast + spread; no lock-on exists to exploit; fire validation |
| Match server DDoS / flooding | Low | Single VPS with provider-level mitigation; rate limits; no public match-server discovery (addresses come only from Nakama) |
| Traffic interception (ENet is unencrypted) | Low | Match traffic is cleartext: an on-path attacker can read game state (positions, scores — the hidden-identity rule is enforced at the wire level in snapshots, §4.3, but not against a network observer), inject or modify packets (no integrity check), and replay them. Mitigations: inputs and hit requests travel on ENet reliable channels, which carry sequence numbers — the server rejects duplicate/out-of-order fire requests; snapshots are idempotent state, so replaying one is harmless; no payment or personal data travels in match traffic. DTLS/encryption is a post-MVP option if warranted. |
| Match-token theft / impersonation | Low | **Correction to Revision 2.1:** single-use, account-bound tokens do NOT prevent impersonation. A token captured on the path (it is presented to the match server over unencrypted ENet) can be replayed within its 15-minute window to join the match **as the token's account** — single-use (§5.2) limits this to a race (whoever presents first wins), it does not prevent it, and account-binding is no defence because the token IS the credential for that account. Consequence: the attacker plays as the victim (and could grief or get the victim's account flagged); they learn nothing beyond what the match itself reveals. Mitigations: tokens are delivered to clients over TLS (Nakama), expire after 15 minutes, are single-use with atomic `jti` consumption, and are consumed at admission; the victim's own first presentation wins the race in the normal case. **Residual risk (accepted for the MVP):** an attacker who wins the race impersonates the victim for that match. DTLS/encryption is the real fix and is a post-MVP option. |
| Account takeover | Low | No passwords in the MVP (device-ID auth); Apple Sign-In deferred to post-MVP |
| NPC / game-state manipulation | Low | Server simulates NPCs; clients receive snapshots only |
| Cheating by collusion (friends feeding eliminations) | Medium (social deduction games invite it) | Not solvable by code in the MVP; report button + server match logs for review (GDD §L.6) |

**Explicitly not built for the MVP:** kernel-level anti-cheat, client attestation, hardware bans, replay-based cheat review tooling. If cheating becomes a real problem after launch, the first step is server-log review and the report system — not a third-party anti-cheat SDK. This is a deliberate scope decision, not an oversight (see ADR-13).

## 6. Player sessions, matchmaking, and reconnect handling

### 6.1 Accounts and sessions — ADR-10 (PROPOSED)

- **MVP auth: device ID.** On first launch the client generates a random device identifier, stores it locally, and registers it with Nakama. No email, no password, no social login. This is the simplest auth that supports accounts, match history, XP, and leaderboards — and it matches the GDD, which specifies no auth method (the GDD's silence is recorded as backlog item B7, not as a decision).
- **Session:** Nakama issues a session token (expiry PROPOSED: 24 hours; refresh on launch — Nakama session expiry is a server setting, `--session.token_expiry_sec`). If a token expires mid-match, the client refreshes it in the background (Nakama refresh tokens); an expired session token never kicks a player from a running match — the match server checks the match token (§5.2), not the session token, during play.
- **Display name:** player-chosen, changeable, non-unique (uniqueness is by account ID, never by name — names are never shown live in a match anyway, GDD §D.7).
- **Post-MVP:** Apple Sign-In (required by Apple if any third-party sign-in is ever offered; also the natural account-recovery path if the device is lost). Do not build it for the MVP.

### 6.2 Matchmaking flow (PROPOSED — implements GDD §C.2)

```
Client: Quick Play → Nakama matchmaking ticket (min 4, max 8, no skill rating in MVP)
  → 30 s countdown (player count shown, e.g. "5/8")
  → if <4 at expiry: one 30 s extension → if still <4: cancel, return to menu
  → if 4–8: the Nakama matched hook calls the allocator (§4.5), which starts a Godot server → clients receive address + token via notification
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
| Nakama down | No new matches; in-progress matches continue to their end | Lobby unavailable message; results are held at the allocator and pulled when Nakama returns (§5.2); unacknowledged deliveries are re-delivered after the 5-minute lease; within the 24-hour window they are not lost |
| VPS down | Everything down | Connection error; nothing to reconnect to. Matches in progress are lost ("Match interrupted", no score); results already stored in Nakama are safe (§4.5) |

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
- **Bandwidth:** NPCs are part of the 15 Hz snapshot (§4.3): 36 NPCs × ~32 bytes ≈ 1.2 KB per snapshot, ~18 KB/s per client for NPCs (lower bound — see §4.3). Total downstream per client ≈ 21 KB/s (§4.3) as a lower bound; real downstream is likely 2–4×. At 8 players per match, one match server sends ~170–680 KB/s total — negligible.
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

- **Backups:** nightly PostgreSQL dump (`pg_dump`) to the provider's object storage (DigitalOcean Spaces or Hetzner Object Storage, ~€1–5/month — PROPOSED; exact destination is a Phase 6 setup task). The Muse VM's home directory is a development machine, not a backup target, and is not used. Retain 7 days. Test a restore once before launch; an untested backup is not a backup.
- **Migrations:** schema changes go through versioned SQL files in the game repo (`backend/migrations/`), applied in order at deploy. No manual database edits in production.

### 8.5 Observability (PROPOSED — minimal, not a platform)

- **Logs:** Nakama + match-server logs to files on the VPS, rotated daily. Match start/end, eliminations, disconnects, errors.
- **Metrics:** three numbers, checked by hand weekly in the MVP: matches played, concurrent matches at peak, server CPU/RAM. No metrics pipeline, no dashboards, no alerting service in the MVP. If the game grows, the first addition is disk/CPU alerting (provider-level), not a metrics stack.
- **No crash reporting in the MVP.** Client crashes are reported by players (TestFlight feedback) until the volume justifies a service.

## 9. Hosting and estimated operational costs

### 9.1 Options compared

| Option | MVP cost (checked Dec 2026) | Region near Dhaka | Ops burden | Verdict |
|---|---|---|---|---|
| **DigitalOcean Droplet, Basic (Singapore)** | **$24/month** (4 GiB RAM, 2 vCPUs, 80 GB SSD, 4 TB transfer; IPv4 included) — official pricing page, checked 25 Dec 2026 | Singapore | Self-managed (Docker, backups, updates) | **RECOMMENDED** |
| Hetzner Cloud CPX22 (Singapore) | ~€26.49–26.99/month + €0.50/month IPv4 (~$31–32/month); 2 vCPU, 4 GB RAM, 80 GB NVMe, 1 TB traffic | Singapore (SIN1, since 2024) | Self-managed | Fallback — same specifications, higher price, less included traffic |
| Hetzner Cloud CX22 / CX23 | Not orderable in Singapore | — | — | **Not an option.** CX22/CX32 are deprecated and no longer available for order (Hetzner Docs, "Deprecated server plans"); the CX line (Intel/AMD shared) is offered in Europe only — Singapore offers Cloud Shared AMD (CPX) and Cloud Dedicated AMD (CCX) only (Hetzner Docs, "Locations"). The v1.0 recommendation of a "CX22-class" Singapore VPS was wrong on both counts and is withdrawn. |
| DigitalOcean Droplet, Basic smaller (Singapore) | $18/month (2 GiB RAM, 2 vCPUs, 60 GB SSD, 3 TB transfer; IPv4 included) | Singapore | Self-managed | Possible cheaper option if 2 GB RAM proves enough in Phase 6 load tests — probably too little for Nakama + PostgreSQL + match servers on one box; do not order it without the load test. |
| Fly.io | Pay-per-use; small VMs ~$2–7/month (UNVERIFIED) | Singapore | Container-native; less control | Fallback |
| Heroic Cloud (managed Nakama) | **$600/month minimum** (1 Nakama CPU + 1 DB CPU) | Managed (NA/EU/Asia) | None (managed) | Rejected for MVP — 25× the VPS cost for a game with no players yet |
| Photon Cloud | Free 20 CCU dev; Basic 200 CCU $8/month; Live 500 CCU $95–125/month | Global | None (managed) | Rejected — Unity-first history, Godot support only arrived in 2026, and it replaces the wrong layer (transport, not accounts/simulation) |
| AWS / GCP | Pay-per-use; small setup ~$20–50/month (UNVERIFIED) | Singapore | Highest complexity | Rejected for MVP — overkill |

### 9.2 Recommendation — ADR-08 (PROPOSED)

**One DigitalOcean Singapore Droplet, Basic ($24/month, 4 GiB RAM, 2 vCPUs, 80 GB SSD, 4 TB transfer, IPv4 included), Docker Compose running Nakama + PostgreSQL + the match-server pool + the allocator.** Rationale: at equivalent 2 vCPU / 4 GB specifications in Singapore, DigitalOcean is the cheapest verified option — $24/month against Hetzner CPX22 at ~€26.49–26.99/month + €0.50 IPv4 (~$31–32/month) — and it includes 4 TB of transfer (against 1 TB) with the IPv4 address included. The VPS is **not** chosen for scale — it is chosen so the game can exist. If it becomes the bottleneck, §11.5 describes the next step (a second, larger VPS — not a re-architecture). **Fallback:** Hetzner CPX22 Singapore (~€27/month) if DigitalOcean Singapore is unavailable. **Correction to v1.0:** the v1.0 recommendation was a Hetzner "CX22-class" Singapore VPS at ~€4–8/month. That plan is deprecated and no longer orderable, and the CX line is not offered in Singapore at all — the v1.0 cost claim was wrong by roughly a factor of five. The architecture (one VPS in Singapore) is unchanged; only the provider, plan, and price change.

**Region note (ASSUMPTION AS-1):** Singapore→Dhaka latency is UNVERIFIED. Bangkok→Singapore is 20–30 ms in published tests; Dhaka is further. Measure the real RTT from Dhaka in Phase 6 before committing to Singapore; if it is above ~80 ms, the 150 ms tolerance still holds, but the margin shrinks and the snapshot/interpolation budget (§4.3) must be re-checked.

### 9.3 Cost tables (prices verified 25 Dec 2026 — see Appendix A for sources; re-verify at purchase time)

**Development (Phase 3–5, no public players):**

| Item | Cost |
|---|---|
| VPS | $0 — no server is needed until the first online version (Phase 6) |
| Domain (masum-emo.me — already owned) | $0 (registered free to 24 Dec 2027) |
| Codemagic (free tier, within 250 min/month) | $0 |
| Apple Developer Program | $0 (not needed until TestFlight) |
| **Total** | **$0/month** |

**Closed testing / first online version (Phase 6–10, tens of concurrent players):**

| Item | Cost |
|---|---|
| VPS (DigitalOcean Basic, 4 GiB / 2 vCPU, Singapore) | $24/month |
| IPv4 address | $0 (included) |
| Codemagic (free tier, or ~$1.90 per extra 20-minute build) | $0–10/month |
| Apple Developer Program | $99/year |
| **Total** | **~$24/month + $99/year (~$32/month equivalent)** |

**Fallback if DigitalOcean Singapore is unavailable:** Hetzner CPX22 Singapore ~€26.49–26.99/month + €0.50 IPv4 (~$31–32/month) — total ~$32/month + $99/year (~$40/month equivalent).

**If the game grows (100+ peak CCU, hundreds of matches/day):**

| Item | Cost |
|---|---|
| Larger/second droplet (8 GiB / 4 vCPU, $48/month, or a second $24 droplet for match servers) | ~$48–72/month |
| Managed backups / object storage | ~$2–5/month |
| Codemagic pay-as-you-go beyond the free tier | ~$10–30/month |
| Apple Developer Program | $99/year (~$8.25/month) |
| **Total** | **~$68–115/month** ($48–72 + $2–5 + $10–30 + $8.25 = $68.25–115.25) |

**What is deliberately NOT budgeted:** Heroic Cloud ($600/month minimum) — rejected for the MVP; any managed Kubernetes, CDN, or analytics service. The architecture must earn those costs with real players first.

## 10. iOS build, testing, and publishing pipeline

### 10.1 The Mac problem, stated plainly (CONFIRMED)

An iPhone build cannot be produced, signed, or shipped without **macOS + Xcode + an Apple Developer account**. This VM has none of those and cannot get them (Xcode only runs on macOS). Masum's PC is Windows and cannot run Xcode. **Mac ownership is unconfirmed.** This is the project's single largest external dependency (Risk R1) and the only genuine architectural blocker. Everything in this section is a workaround for it — none of it removes it.

### 10.2 Pipeline options compared

| Option | Cost (checked Dec 2026) | How it works | Verdict |
|---|---|---|---|
| **Codemagic (cloud Mac CI)** | Free personal tier: **250 macOS M2 minutes/month** (cut from 500 in late 2026 — verify at signup); beyond that $0.095/min M2 | Push code → Codemagic builds the Xcode project on a Mac mini, signs with stored certificates, uploads to TestFlight | **RECOMMENDED** |
| GitHub Actions `macos-*` runners | macOS runners $0.062/min (3–4 core M1/Intel); included compute usage is $12/month on the Free plan — a monetary amount, not minutes (≈193 macOS minutes/month free for a private repo; a 20-minute build costs $1.24 beyond that). Standard runners are free in public repositories only — the game repo is private, so billing applies. (GitHub Docs, "About billing for GitHub Actions", checked 25 Dec 2026.) | Same idea, inside GitHub | Fallback — more configuration, same Mac dependency |
| Borrow / rent a Mac | Mac mini day pass cited at $15/day, $59/week in a 2026 test (UNVERIFIED — do not treat as a quote) | Physical or remote Mac; Xcode by hand | Fallback for a one-off build, not a pipeline |
| Buy a used Mac mini | ~$300–600 one-off (UNVERIFIED — market price) | Own the Mac step outright | Only if the game earns it; not for the MVP |
| Skip iOS; ship on desktop/web first | $0 | Test the game where it can be built | **Testing fallback only** (§10.6) — never the release plan |

### 10.3 Recommended pipeline — ADR-09 (PROPOSED)

One Codemagic job on a Mac mini M2 does the whole iOS build. The `codemagic.yaml` file lives at the root of the `pigeon-game` repo; Codemagic runs it on every push to `main` (webhook). Codemagic does not preinstall Godot — the workflow downloads the official macOS binaries in a script step.

```
Codemagic (Mac mini M2, instance_type: mac_mini_m2)
1. Check out the game repo (codemagic.yaml at the root)
2. Install the pinned Godot 4.8.x + matching export templates
   (download the official macOS arm64 binaries in a script step)
3. Inject the real App Store Team ID into export_presets.cfg
   from Codemagic secrets (the committed preset carries a
   10-character placeholder — see step 3 below)
4. godot --headless --export-release "iOS" → *.xcodeproj + .pck
   (the export runs ON the Mac — the official Godot path)
5. xcode-project build-ipa (sign with stored certificates /
   App Store Connect API key)
6. Upload to TestFlight (app_store_connect integration)
7. Report back (build log + link)
```

Steps, in order:

1. **Phase 3 setup:** install Godot 4.8.x + export templates on this VM. **Optional:** run the iOS export once locally with the placeholder Team ID and confirm the `.xcodeproj` is produced (ASSUMPTION AS-3). **This step is explicitly optional: it must not block Phase 3, and it is not an acceptance criterion for Phase 3 or for the iOS pipeline.** The pipeline's acceptance test is the Codemagic Mac job (steps 2–7, export on macOS) succeeding end to end. **Note the official position:** the Godot Docs ("Exporting for iOS") state "You must export for iOS from a computer running macOS with Xcode installed." The Linux headless export is a tested shortcut reported in 2026 tests, not an official path — it is a local verification step only, and may be skipped entirely. **The pipeline does not depend on it** (correction to v1.0, which had the Linux VM generate the Xcode project for Codemagic to build without ever defining how it got there).
2. **Bundle ID (PROPOSED, not registered):** `me.masum-emo.pigeon`. Do not register it anywhere until Phase 2 is approved — registration is free but it should match the final title decision (OD-01, working title).
3. **App Store Team ID:** the committed export preset (`export_presets.cfg`) carries a **10-character placeholder Team ID** for local use. The Godot Docs confirm the Team ID and Bundle ID are required and that leaving them blank makes the exporter throw an error, and that the exporter expects a 10-character code — a placeholder of exactly 10 characters passes the format check, so the local export test can run. The **real** Team ID is stored as a Codemagic secret and injected into `export_presets.cfg` by the CI script before the export; the placeholder is grep-verified out of any build that signs. The Apple Developer account itself is still created when TestFlight testing is near (Phase 10/11), not now (AD-11). Cost $99/year (CONFIRMED — Apple).
4. **Certificates:** Codemagic generates/stores the distribution certificate + provisioning profile (automatic signing via the App Store Connect API key is the recommended route — Codemagic Docs, "iOS native apps"). Certificates live in Codemagic secrets, never in git.
5. **Build trigger:** every push to `main` runs the Codemagic workflow (free tier: 250 min/month ≈ 12 twenty-minute builds/month — enough for the MVP). A build that exceeds the free tier costs ~$1.90 per 20-minute build — cheap enough to pay per build rather than subscribe.
6. **TestFlight:** internal testers first (Masum's iPhone 12 Pro), then external testers (up to 10,000 — far beyond MVP needs). TestFlight builds expire after 90 days; rebuild before they lapse.
7. **App Store:** submit from Codemagic's upload; App Store review is a process step, not a technical one (review guidelines, screenshots, description — Phase 11).

### 10.4 What is built where (PROPOSED)

| Artifact | Built on | Notes |
|---|---|---|
| Greybox + logic tests | This Linux VM (headless Godot) | Phase 3–6; no Mac needed |
| Xcode project (`.xcodeproj` + `.pck`) | Codemagic Mac mini (Godot export on macOS — the official path) | Generated by the CI job, never committed |
| Local export verification (`.xcodeproj` produced?) | This Linux VM (headless export, placeholder Team ID) | Optional verification only; not part of the build path, not a Phase 3 gate, not an acceptance criterion |
| Signed `.ipa` / TestFlight build | Codemagic Mac mini | Needs Apple Developer account + certificates |
| Match server binary (headless Godot) | This Linux VM | Same project, exported Linux dedicated-server build (dedicated-server export preset) |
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

- Downstream per client ≈ 21 KB/s (§4.3) as a lower bound, ~21–85 KB/s with the 2–4× overhead. Upstream per client ≈ 2 KB/s (inputs + occasional hit requests). A 5:00 match uses ~6–25 MB downstream per player — trivial on any connection.
- One match server sends ~170–680 KB/s total at 8 players (**170 KB/s is the lower bound**, not the upper estimate — see §4.3; real downstream per client is likely 2–4× the 21 KB/s lower bound). A 2 vCPU VPS (DigitalOcean Basic $24/month or Hetzner CPX22 ~€27/month) can host several concurrent matches before CPU, not bandwidth, becomes the limit.

### 11.5 Scaling path — deliberately boring (PROPOSED)

| Stage | Trigger (measured, not guessed) | Change |
|---|---|---|
| 0 — MVP | — | One VPS: Nakama + PostgreSQL + match servers + allocator |
| 1 | One VPS CPU sustained >70% during peak, or match start latency grows | Move match servers to a second VPS (same size); Nakama + DB stay on the first. The second VPS gets its own token secret (new `kid`); Nakama's key set is updated at provisioning (§5.2). |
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
| No Mac, no Xcode | iOS builds go through Codemagic (§10). The Godot export itself runs on the Codemagic Mac (the official path); the Linux export on this VM is optional verification only — it is not a Phase 3 gate and not an acceptance criterion. Never attempt an iOS build on this VM. |

### 12.2 Repository layout (PROPOSED — ADR-11)

- **New private repo `pigeon-game`** (owner emo412): the game project, the backend (Nakama config, migrations, allocator), `tools/setup.sh`, CI configs, tests. Created in Phase 3 setup, not now.
- **`pigeon-game-docs`** (this repo, already public): design + architecture docs, kept as the durable record. Phase 2 docs go under `Phase-2/`.
- **Never touch `emo412.github.io`** (reserved for the CS portfolio — CONFIRMED instruction from Phase 0/1).

### 12.3 Setup and recovery (PROPOSED)

`tools/setup.sh` (written in Phase 3 setup, not now) must, from a bare VM: install Godot 4.8.x (pinned patch version + checksum) and the matching export templates; install Blender via apt (+ `libegl1`/`libgl1` for headless rendering, as on 24 Dec); verify `godot --version` and `blender --version`; print a recovery report. If the VM is replaced, running this one script restores the toolchain. No manual steps, no tribal knowledge.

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
| §D Identification and deception | §3.3, §4.3, §5 (no name tags — enforced by the snapshot schema: opaque per-match IDs, no account IDs or display names in-match) |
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
3. **Allocator is a small HTTP service + fixed pool, not a platform.** Concurrent-match capacity is a fixed pool in Phase 6a (§4.4). If matches queue, the pool grows by hand. (Correction to v1.0, which called it a script.)
4. **Device-ID auth has no recovery.** Lose the device, lose the account (until Apple Sign-In arrives post-MVP). Accepted for the MVP; stated in §6.1 so it is a known trade, not a surprise.
5. **No analytics, no crash reporting.** Blind spots until volume justifies them (§8.5). Accepted for the MVP.
6. **Godot version risk.** If 4.8.x has an iOS export regression, the fallback is 4.7.2 (the latest 4.7 patch) — verify at setup (Risk R4).

## Appendix A — References (checked 25 December 2026)

- Godot Engine, *Exporting for iOS* (docs.godotengine.org) — "You must export for iOS from a computer running macOS with Xcode installed." App Store Team ID and Bundle ID are required; leaving them blank makes the exporter throw an error; the Team ID is a 10-character code.
- Godot 4.8 stable (10 Dec 2026 — official release page and 4.8-stable release on GitHub, godotengine/godot; verified 25 Dec 2026). Migration guide "Upgrading from Godot 4.7 to Godot 4.8" (docs.godotengine.org): "For most games and apps made with 4.7 it should be relatively safe to migrate to 4.8." GDScript-relevant breaking changes: `Image.compress()` swaps `astc_format` for `profile`; `Node3D._enter_world()` / `_exit_world()` removed; no nested-class inheritance; string-literal comments warn. C# needs .NET 10 (not applicable). No iOS-export breaking change is listed.
- Godot iOS export on Windows/Linux writes the Xcode project with the warning "`.ipa` can only be built on macOS" (2026 test, Godot 4.7.2) — a tested shortcut, not the official path.
- Heroic Labs / Nakama pricing: open source free (Apache 2.0); Heroic Cloud $400/Nakama CPU + $200/DB CPU/month, smallest $600/month; Godot SDK, Go/TypeScript/Lua runtime, PostgreSQL storage
- Heroic Labs, Nakama server-authoritative multiplayer docs (nakama-docs on GitHub): the matchmaker matched callback (`RegisterMatchmakerMatched`) runs in server runtime code and can create a match. The FleetManager pattern (Gameye and Edgegap guides): the matched hook calls an external allocator and notifies players with the connection info (`NotifyConnectionInfo`). Nakama client SDK documentation (heroiclabs/nakama-godot): sessions are JWTs; session expiry is settable with `--session.token_expiry_sec`.
- Nakama self-hosted on a VPS $10–20/month (2026 guide)
- Codemagic pricing (codemagic.io/pricing, verified 25 Dec 2026): free personal tier 250 macOS M2 minutes/month; M2 $0.095/min, M4 $0.114/min, Linux/Windows $0.045/min. Codemagic Docs, "Using codemagic.yaml" and "iOS native apps" (docs.codemagic.io): `codemagic.yaml` at the repo root, `instance_type: mac_mini_m2`, scripts run after checkout, `xcode-project build-ipa`, code signing via App Store Connect API key or uploaded certificates.
- GitHub Docs, "About billing for GitHub Actions" (checked 25 Dec 2026): macOS runners $0.062/min; included compute usage $12/month on the Free plan (a monetary amount, not minutes); standard runners free in public repositories only.
- Hetzner Cloud (checked 25 Dec 2026): CX22/CX32 are deprecated and no longer available for order (Hetzner Docs, "Deprecated server plans"); the CX line is offered in Europe only — Singapore offers Cloud Shared AMD (CPX) and Cloud Dedicated AMD (CCX) only (Hetzner Docs, "Locations"); Singapore CPX22 (2 vCPU, 4 GB RAM, 80 GB NVMe, 1 TB traffic) €26.49–26.99/month + €0.50 IPv4 (price guides verified Jul–Dec 2026; confirm in the Hetzner Console at order time); Singapore traffic overage $8.49/TB (hetzner.com/cloud-singapore). Singapore datacenter (SIN1) since 2024.
- DigitalOcean Droplets (digitalocean.com/pricing/droplets, checked 25 Dec 2026): Basic 4 GiB / 2 vCPUs / 80 GB SSD / 4 TB transfer $24/month; Basic 2 GiB / 2 vCPUs / 60 GB SSD / 3 TB transfer $18/month; public IPv4 included for Bundled Plans.
- Photon Engine pricing: free 20 CCU dev; Basic 200 CCU $8/month; Live 500 CCU $95–125/month; PUN 2 legacy, Fusion/Quantum current
- Apple Developer Program $99/year (CONFIRMED — Phase 0 and 2026 guides)

## Appendix B — Glossary

- **Authoritative server:** the server simulates the game and decides all outcomes; clients display what the server says.
- **Dedicated server:** a headless game process with no player, no rendering — it exists only to run matches.
- **Nakama:** Heroic Labs' open-source game server (accounts, matchmaking, storage, leaderboards, realtime).
- **Allocator:** the small HTTP service that starts a match-server process per match and hands its address and port to Nakama; it never mints, returns, or sees match tokens — Nakama is the sole token issuer (§4.4/§4.5, §5.2).
- **Fleet Manager:** Nakama's Go-runtime interface for requesting external dedicated game servers from the matchmaker matched hook; the allocator in this design implements the same pattern.
- **Match token:** a single-use JWT issued by Nakama (sole issuer) per player per match, bound to (account ID, match ID, expiry 15 minutes), with a unique `jti`; the match server verifies the HMAC signature locally and atomically consumes the `jti` before admitting a peer (§5.2).
- **Snapshot:** a periodic full-state update from the server to clients (here: 15 Hz, PROPOSED).
- **Tick:** one server simulation step (here: 30 Hz, PROPOSED).
- **CCU:** concurrently connected users.
- **TestFlight:** Apple's beta-testing service; builds expire after 90 days.
