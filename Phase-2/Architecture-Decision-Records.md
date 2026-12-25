# Architecture Decision Records — Pigeon Multiplayer Game

**Document:** `Architecture-Decision-Records.md`
**Date:** 25 December 2026 (Phase 2)
**Phase:** Phase 2 — Technical Architecture (In Progress — awaiting ChatGPT review and user approval)
**Companion document:** `Technical-Architecture-v1.0.md`
**Status:** All records below are **PROPOSED** until the user approves Phase 2. None is a final decision yet.

## How to read this document

Each record follows the same shape: **Context** (the problem and the constraints), **Decision** (what is recommended), **Alternatives considered** (what was rejected and why), **Consequences** (what follows from the decision, good and bad). A record is superseded only by a new record that names it; old records are never silently edited. The five gameplay baselines from Phase 1 remain PROPOSED — AWAITING USER APPROVAL and are not decided here.

---

## ADR-01 — Game engine: Godot 4.7.x with GDScript

**Status:** PROPOSED

**Context:** The game is iPhone-first, 3D, online multiplayer, built by a solo developer on a Linux VM with no GPU or display, with a Windows PC (integrated graphics) and an iPhone 12 Pro for testing. The Master Plan names Godot 4 as the candidate and requires server authority. The engine must run headless on the VM, export an iOS build path, and stay free.

**Decision:** Use **Godot 4.7.x (latest stable at Phase 3 setup; 4.7.2 was latest stable checked 25 Dec 2026) with GDScript**. Pin the exact patch version at setup; upgrade only between phases.

**Alternatives considered:**
- Godot 4 + C# — rejected: iOS export is experimental and requires macOS to export, removing the headless-export shortcut (§10 of the architecture doc).
- Unity — rejected: larger install and toolchain, C# only, heavier editor on integrated graphics, licence terms to track.
- Unreal Engine 5 — rejected: far heavier (disk, RAM, GPU) and C++; wrong scale for a solo first game.
- Custom engine — rejected: months of engine work before any game exists.

**Consequences:** Small download (~70–125 MB editor + ~1.3 GB export templates); Python-like language matching the developer's background; built-in 3D, navigation, animation, and multiplayer; the Mac/Xcode dependency remains (it moves to the export step, it does not disappear).

---

## ADR-02 — Renderer: Mobile, with Compatibility fallback

**Status:** PROPOSED

**Context:** iPhone-first performance, battery, and heat matter (Master Plan §4.4). The target range spans the iPhone 12 Pro (test device) down to an undecided minimum model.

**Decision:** **Mobile renderer** as primary; **Compatibility renderer** as the fallback, switchable by project setting. Turn on ETC2/ASTC texture compression (required for iOS export).

**Alternatives considered:**
- Compatibility only — rejected: gives up the documented iPhone rendering path and its performance on modern devices.
- Forward+ renderer — rejected: desktop-class renderer, wrong for mobile battery/heat.

**Consequences:** Best performance on modern iPhones; a fallback exists if the minimum model needs it; no ray tracing or heavy post-processing in the MVP.

---

## ADR-03 — Backend: Nakama (open source, self-hosted) for accounts, matchmaking, storage, leaderboards

**Status:** PROPOSED

**Context:** The game needs accounts, sessions, matchmaking (30 s lobby), storage (profiles, XP, cosmetics), leaderboards, and lobby signalling — but not a managed bill. The Master Plan names "Nakama or another suitable authoritative multiplayer backend".

**Decision:** **Nakama open source (Apache 2.0), self-hosted** on the MVP VPS, with PostgreSQL. Use its official Godot SDK (GDScript).

**Alternatives considered:**
- Heroic Cloud (managed Nakama) — rejected for the MVP: $600/month minimum for a game with no players yet.
- Photon Cloud — rejected: Unity-first history, Godot support only arrived in 2026, and it sells transport/CCU rather than the accounts/matchmaking/storage layer Nakama provides; it does not replace the authoritative simulation.
- PlayFab / Firebase — rejected: managed BaaS with per-use pricing and a heavier integration for a solo developer; no Godot-first fit.
- No backend (pure peer-to-peer) — rejected: violates the Master Plan's server-authority requirement.

**Consequences:** $0 licence cost; full control; the team (one developer + Muse) runs upgrades, backups, and monitoring. Nakama does **not** run the match simulation (see ADR-04).

---

## ADR-04 — Match simulation: headless Godot dedicated server, one process per match

**Status:** PROPOSED

**Context:** The Master Plan requires server authority for hits, eliminations, and scores. The GDD's rules (flight state machine, NPC behaviour, scoring) are intricate and were revised three times for contradictions.

**Decision:** Run the match simulation in a **headless Godot dedicated server** (the same project and GDScript codebase as the client), one process per match, authoritative. Nakama handles the meta-layer only (ADR-03).

**Alternatives considered:**
- Nakama-only authoritative match handler (Go/TypeScript/Lua) — rejected: the match rules would be implemented twice (GDScript for the client, Go/TS/Lua for the server), guaranteeing logic drift.
- Listen server (a player's client hosts) — rejected: the host controls the simulation; fails the server-authority requirement and the anti-cheat posture.
- Deterministic lockstep (all clients simulate from a seed) — rejected: one desync breaks the match; fragile on mobile networks.

**Consequences:** Game logic is written once; Godot physics/navigation are shared between client and server; the cost is a small allocator service (§4.4 of the architecture doc) and two services to operate instead of one.

---

## ADR-05 — Match transport: ENet (UDP) via Godot's built-in multiplayer

**Status:** PROPOSED

**Context:** The match needs low-latency, loss-tolerant state updates (snapshots) plus reliable delivery for inputs and hit requests, with no extra dependency.

**Decision:** **ENet** through Godot's built-in `MultiplayerPeer`: unreliable channel for snapshots, reliable channel for inputs and hit requests. Nakama realtime (WebSocket) is used only for lobby signalling, not for match traffic.

**Alternatives considered:**
- WebSocket for match traffic — rejected: TCP head-of-line blocking hurts real-time state; wrong tool for 15 Hz snapshots.
- WebRTC — rejected: more setup (signalling, ICE) for no MVP benefit.
- Custom UDP protocol — rejected: re-implementing what ENet already does.

**Consequences:** No extra library; reliable + unreliable channels in one peer; ENet is proven in Godot multiplayer. NAT traversal beyond direct connections is a later concern (clients connect to a public VPS, not to each other).

---

## ADR-06 — NPC simulation: server-side, same codebase

**Status:** PROPOSED

**Context:** NPCs must be indistinguishable from humans in behaviour, and every client must see the same flock. The GDD specifies an 8-state NPC machine with personality seeds and jitter.

**Decision:** Simulate NPCs **on the authoritative match server** in GDScript. Clients interpolate NPC positions from snapshots and play animations; they never simulate NPC behaviour.

**Alternatives considered:**
- Client-side NPCs — rejected: clients would disagree about where NPCs are.
- Deterministic lockstep NPCs — rejected: same fragility as ADR-04's lockstep alternative.

**Consequences:** One truth for the flock; server CPU cost is small (36 simple state machines at 30 Hz); NPC state travels only in snapshots (no per-NPC RPCs).

---

## ADR-07 — Database: PostgreSQL (via Nakama)

**Status:** PROPOSED

**Context:** Accounts, profiles, match history, leaderboards, and reports need durable storage with backups.

**Decision:** **PostgreSQL**, managed by Nakama, on the same VPS for the MVP. Schema changes go through versioned SQL migrations in the game repo.

**Alternatives considered:**
- SQLite — rejected: no concurrent server access model for Nakama + match servers; wrong tool once a second writer exists.
- CockroachDB — rejected: Nakama supports it, but PostgreSQL is simpler to run and back up on one VPS.
- Managed database — rejected for the MVP: extra monthly cost before there are players.

**Consequences:** One database to back up (nightly `pg_dump`, 7-day retention); the split to a dedicated database host is scaling stage 2 (§11.5 of the architecture doc), triggered by measured load.

---

## ADR-08 — Hosting: one Hetzner Singapore VPS for the MVP

**Status:** PROPOSED

**Context:** The MVP needs one machine for Nakama + PostgreSQL + match servers + allocator, close to Dhaka, at the lowest credible cost, operable by one developer.

**Decision:** **One Hetzner Cloud VPS in Singapore, CX22-class (2 vCPU, 4 GB RAM, 40 GB NVMe), ~€4–8/month + €0.50/month IPv4** (prices UNVERIFIED — verify at order time). Docker Compose runs all services on the one box.

**Alternatives considered:**
- DigitalOcean / Fly.io Singapore — fallbacks if Hetzner Singapore is unavailable; slightly higher cost, same self-managed burden.
- Heroic Cloud — rejected: $600/month minimum (ADR-03).
- AWS / GCP — rejected for the MVP: highest complexity and cost for no benefit at this scale.
- No server (local-only greybox forever) — rejected: the game is online multiplayer; the server must exist by Phase 6.

**Consequences:** ~€5/month all-in during development; single point of failure (accepted for the MVP); Singapore latency from Dhaka is UNVERIFIED and must be measured in Phase 6 (Assumption AS-1).

---

## ADR-09 — iOS build: export on Linux, build and sign on Codemagic (free tier)

**Status:** PROPOSED

**Context:** No Mac, no Xcode, no Apple Developer account on record. An iPhone build cannot be produced without macOS + Xcode + the $99/year account. The pipeline must work without buying a Mac.

**Decision:** Export the Xcode project headless on the Linux VM (tested shortcut: Godot writes the `.xcodeproj` on Linux with a warning), then **build, sign, and upload to TestFlight on Codemagic's free personal tier (250 macOS M2 minutes/month; beyond that $0.095/min)**. Certificates live in Codemagic secrets, never in git.

**Alternatives considered:**
- GitHub Actions `macos-*` runners — fallback: same Mac dependency, more configuration.
- Borrow/rent a Mac — fallback for a one-off build, not a pipeline.
- Buy a used Mac mini — only if the game earns it; not for the MVP.
- Skip iOS — rejected as a release plan; desktop builds are a testing fallback only (§10.6 of the architecture doc).

**Consequences:** $0 build cost within the free tier (~12 twenty-minute builds/month); the Apple Developer account ($99/year) is still required for TestFlight/App Store; the free tier was cut from 500 to 250 minutes in late 2026 — verify at signup.

---

## ADR-10 — Authentication: device ID for the MVP; no passwords

**Status:** PROPOSED

**Context:** The GDD specifies no auth method. The MVP needs accounts (for XP, match history, leaderboards) with the least friction and the smallest data-protection surface.

**Decision:** **Device-ID auth** — a random identifier generated on first launch, stored locally, registered with Nakama. No email, no password, no social login in the MVP. Apple Sign-In is deferred to post-MVP (it is also the account-recovery path).

**Alternatives considered:**
- Email + password — rejected: passwords need reset flows, breach handling, and support; overkill for the MVP.
- Apple Sign-In now — rejected for the MVP: needs the Apple Developer account and review setup before they are needed; deferred, not forgotten.
- Guest-only (no accounts) — rejected: XP, match history, and leaderboards need a stable identity.

**Consequences:** Zero-friction onboarding; minimal personal data (nothing to breach); **no account recovery if the device is lost** until Apple Sign-In arrives — stated openly in the architecture doc (§6.1, §14.4), not hidden.

---

## ADR-11 — Repositories: new private `pigeon-game` repo for code; docs stay in `pigeon-game-docs`

**Status:** PROPOSED

**Context:** The design docs live in the public `pigeon-game-docs` repo. Game code, backend config, and CI need their own home, and the code should not be public while the game is unreleased.

**Decision:** Create a **new private repo `pigeon-game`** (owner emo412) in Phase 3 setup for the Godot project, backend, tools, and CI. Keep `pigeon-game-docs` as the durable public record for design + architecture docs. Never touch `emo412.github.io` (reserved for the CS portfolio).

**Alternatives considered:**
- Code in `pigeon-game-docs` — rejected: mixes public design docs with private unreleased code.
- Monorepo with everything public — rejected: exposes unreleased code and any secrets-adjacent config.
- Monorepo with everything private — rejected: the design docs are already public and reviewed there; moving them breaks the review trail.

**Consequences:** Two repos to keep in sync at the phase level (docs reference code by commit when needed); the Phase 2 docs themselves are committed to `pigeon-game-docs` under `Phase-2/`.

---

## ADR-12 — Development workflow: headless-first on the Linux VM, setup script as the source of truth

**Status:** PROPOSED

**Context:** The VM has no GPU/display, and system packages do not survive VM replacement (Phase 0 finding). Tooling must be reproducible from a bare VM or it will rot.

**Decision:** All Godot/Blender work on this VM is **headless**; every tool install is a script in the repo (`tools/setup.sh`) that reinstalls the pinned Godot version, matching export templates, and Blender from scratch. Visual checks happen on Masum's PC (Godot editor) or the iPhone (TestFlight).

**Alternatives considered:**
- GUI editor on the VM (via virtual display) — rejected: no GPU; slow and fragile.
- Do all development on Masum's PC — rejected: Muse works on the VM; the PC is for visual checks and playtests, not the primary build machine.
- Manual installs documented in a wiki — rejected: manual steps are forgotten; the script is the documentation.

**Consequences:** VM replacement costs one script run instead of a day of re-discovery; headless testing (unit + integration) becomes the default, which also improves testability.

---

## ADR-13 — Anti-cheat: server validation only for the MVP

**Status:** PROPOSED

**Context:** Competitive integrity matters (Master Plan §4.3), but the player base starts at zero and the budget is ~€5/month. Third-party anti-cheat SDKs cost money, add client complexity, and raise privacy questions.

**Decision:** **Server validation only** — authoritative simulation, speed/fire-rate/range/state validation, snap-back and kick for persistent violations, session tokens, and the report button with server match logs. No kernel-level anti-cheat, no client attestation, no hardware bans in the MVP.

**Alternatives considered:**
- Third-party anti-cheat SDK — rejected for the MVP: cost, client complexity, and no players to protect yet.
- Client-side cheat detection — rejected: a modified client can lie about its own checks; only the server's word counts.
- No validation (trust the client) — rejected: violates the Master Plan.

**Consequences:** Cheating by a determined attacker is possible but pointless (they can only lie about their own inputs, and the server validates those); collusion is handled by reports + logs, not by code. If cheating becomes a real problem after launch, the first step is log review — not an SDK purchase.

---

## Superseded records

None yet. When a decision changes, the old record stays here with a "Superseded by ADR-XX" note, and the new record states what changed and why.
