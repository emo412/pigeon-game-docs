# Architecture Decision Records — Pigeon Multiplayer Game

**Document:** `Architecture-Decision-Records.md`
**Date:** 25 December 2026 (Phase 2) — Revision 2.3 prepared 25 December 2026 (LOCAL ONLY — NOT YET PUSHED — awaiting user approval)
**Phase:** Phase 2 — Technical Architecture (In Progress — awaiting user approval of Revision 2.3)
**Companion document:** `Technical-Architecture-v1.0.md` (v1.3, Revision 2.3)
**Status:** All records below are **PROPOSED** until the user approves Phase 2. None is a final decision yet. Revision 2.1 changes ADR-01 (Godot 4.8.x), ADR-08 (DigitalOcean Singapore primary), and ADR-09 (Codemagic single job), and adds consequences to ADR-03, ADR-04, ADR-05, and ADR-13. Revision 2.2 corrects the token-issuer contradiction (ADR-04, ADR-13: Nakama is the sole token issuer), the ENet threat-model error (ADR-05, ADR-13: tokens do not prevent impersonation), and marks the Linux export verification explicitly optional (ADR-09). Revision 2.3 changes no ADR record's decision; it specifies the token-secret provisioning and the results-acknowledgement protocol in the architecture document (§5.2, §4.5).

## How to read this document

Each record follows the same shape: **Context** (the problem and the constraints), **Decision** (what is recommended), **Alternatives considered** (what was rejected and why), **Consequences** (what follows from the decision, good and bad). A record is superseded only by a new record that names it; old records are never silently edited. The five gameplay baselines from Phase 1 remain PROPOSED — AWAITING USER APPROVAL and are not decided here.

---

## ADR-01 — Game engine: Godot 4.8.x with GDScript

**Status:** PROPOSED

**Context:** The game is iPhone-first, 3D, online multiplayer, built by a solo developer on a Linux VM with no GPU or display, with a Windows PC (integrated graphics) and an iPhone 12 Pro for testing. The Master Plan names Godot 4 as the candidate and requires server authority. The engine must run headless on the VM, export an iOS build path, and stay free.

**Decision:** Use **Godot 4.8.x (latest stable at Phase 3 setup; 4.8 stable released 10 December 2026 — Godot's official release page; check for a 4.8.1 maintenance release at setup and pin the latest 4.8 patch) with GDScript**. Pin the exact patch version at setup; upgrade only between phases. **Correction to v1.0:** v1.0 recommended 4.7.x on the claim that 4.8 was in beta. That was wrong — 4.8 went stable on 10 December 2026. Compatibility was checked before recommending the pin (official "Upgrading from Godot 4.7 to Godot 4.8" migration guide, 25 Dec 2026): for a new GDScript project the move is safe — the guide says "For most games and apps made with 4.7 it should be relatively safe to migrate to 4.8." The GDScript-relevant breaking changes are `Image.compress()` swapping `astc_format` for `profile`, `Node3D._enter_world()` / `_exit_world()` removed, no nested-class inheritance, and string-literal comments warning; C# needs .NET 10 (not applicable).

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

**Consequences:** $0 licence cost; full control; the team (one developer + Muse) runs upgrades, backups, and monitoring. Nakama does **not** run the match simulation (see ADR-04). **Nakama-side code is written in Go** — the Go runtime is required for the FleetManager pattern the allocator uses (see ADR-04 and architecture §4.5).

---

## ADR-04 — Match simulation: headless Godot dedicated server, one process per match

**Status:** PROPOSED

**Context:** The Master Plan requires server authority for hits, eliminations, and scores. The GDD's rules (flight state machine, NPC behaviour, scoring) are intricate and were revised three times for contradictions.

**Decision:** Run the match simulation in a **headless Godot dedicated server** (the same project and GDScript codebase as the client), one process per match, authoritative. Nakama handles the meta-layer only (ADR-03).

**Alternatives considered:**
- Nakama-only authoritative match handler (Go/TypeScript/Lua) — rejected: the match rules would be implemented twice (GDScript for the client, Go/TS/Lua for the server), guaranteeing logic drift.
- Listen server (a player's client hosts) — rejected: the host controls the simulation; fails the server-authority requirement and the anti-cheat posture.
- Deterministic lockstep (all clients simulate from a seed) — rejected: one desync breaks the match; fragile on mobile networks.

**Consequences:** Game logic is written once; Godot physics/navigation are shared between client and server; the cost is a small allocator HTTP service (§4.4/§4.5 of the architecture doc) and two services to operate instead of one. The matchmaker matched hook (Go runtime code) calls the allocator over HTTP for allocation only, mints the match tokens itself, and notifies players with the address, port, and token; Nakama has no built-in call to an external allocator. **Correction to Revision 2.1:** the allocator never mints, returns, or sees tokens — Nakama is the sole token issuer (architecture §5.2).

---

## ADR-05 — Match transport: ENet (UDP) via Godot's built-in multiplayer

**Status:** PROPOSED

**Context:** The match needs low-latency, loss-tolerant state updates (snapshots) plus reliable delivery for inputs and hit requests, with no extra dependency.

**Decision:** **ENet** through Godot's built-in `MultiplayerPeer`: unreliable channel for snapshots, reliable channel for inputs and hit requests. Nakama realtime (WebSocket) is used only for lobby signalling, not for match traffic.

**Alternatives considered:**
- WebSocket for match traffic — rejected: TCP head-of-line blocking hurts real-time state; wrong tool for 15 Hz snapshots.
- WebRTC — rejected: more setup (signalling, ICE) for no MVP benefit.
- Custom UDP protocol — rejected: re-implementing what ENet already does.

**Consequences:** No extra library; reliable + unreliable channels in one peer; ENet is proven in Godot multiplayer. NAT traversal beyond direct connections is a later concern (clients connect to a public VPS, not to each other). **ENet traffic is unencrypted** (no TLS/DTLS); accepted for the MVP — no payment or personal data in match traffic. **Correction to Revision 2.1:** the claim that single-use, account-bound tokens prevent impersonation was wrong — a stolen token can be replayed within its window to join as its account (architecture §5.3, token-theft row); single-use limits this to a race, it does not prevent it. DTLS/encryption is a post-MVP option.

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

## ADR-08 — Hosting: one DigitalOcean Singapore Droplet for the MVP

**Status:** PROPOSED

**Context:** The MVP needs one machine for Nakama + PostgreSQL + match servers + allocator, close to Dhaka, at the lowest credible cost, operable by one developer.

**Decision:** **One DigitalOcean Droplet, Basic, in Singapore ($24/month: 4 GiB RAM, 2 vCPUs, 80 GB SSD, 4 TB transfer; public IPv4 included).** Docker Compose runs all services on the one box. **Correction to v1.0 (mandatory — finding F-01):** v1.0 recommended a Hetzner "CX22-class" Singapore VPS at ~€4–8/month. That plan is deprecated and no longer available for order, and the CX line is not offered in Singapore at all (Hetzner Docs, "Deprecated server plans" and "Locations"). At equivalent 2 vCPU / 4 GB specifications in Singapore, DigitalOcean ($24/month) is cheaper than Hetzner CPX22 (~€26.49–26.99/month + €0.50 IPv4, ~$31–32/month) and includes 4 TB of transfer (against 1 TB) with the IPv4 address included. Prices verified 25 Dec 2026 (digitalocean.com/pricing/droplets; Hetzner price guides verified Jul–Dec 2026); re-verify at order time. No VPS is needed during development (Phases 3–5, $0) — the server is ordered in Phase 6.

**Alternatives considered:**
- Hetzner CPX22 Singapore (~€27/month) — fallback if DigitalOcean Singapore is unavailable; same specifications, higher price, less included traffic.
- DigitalOcean Basic smaller ($18/month, 2 GiB RAM / 2 vCPUs) — possible cheaper option if 2 GB RAM proves enough in Phase 6 load tests; probably too little for Nakama + PostgreSQL + match servers on one box.
- Fly.io Singapore — fallback; prices UNVERIFIED.
- Heroic Cloud — rejected: $600/month minimum (ADR-03).
- AWS / GCP — rejected for the MVP: highest complexity and cost for no benefit at this scale.
- No server (local-only greybox forever) — rejected: the game is online multiplayer; the server must exist by Phase 6.

**Consequences:** ~$24/month during closed testing (Phases 3–5: $0, no server yet); single point of failure (accepted for the MVP); Singapore latency from Dhaka is UNVERIFIED and must be measured in Phase 6 (Assumption AS-1).

---

## ADR-09 — iOS build: one Codemagic job on a Mac mini M2 (export, build, and sign on the Mac)

**Status:** PROPOSED

**Context:** No Mac, no Xcode, no Apple Developer account on record. An iPhone build cannot be produced without macOS + Xcode + the $99/year account. The pipeline must work without buying a Mac.

**Decision:** **One Codemagic workflow on a Mac mini M2** (`codemagic.yaml` at the repo root, `instance_type: mac_mini_m2`): the job checks out the repo, installs the pinned Godot 4.8.x + matching export templates, injects the real App Store Team ID into `export_presets.cfg` from Codemagic secrets, exports the Xcode project **on the Mac** (`godot --headless --export-release "iOS"`), then builds, signs, and uploads to TestFlight on Codemagic's free personal tier (250 macOS M2 minutes/month; beyond that $0.095/min). Certificates live in Codemagic secrets, never in git. **Correction to v1.0 (mandatory — finding F-02):** v1.0 had the Linux VM generate the Xcode project for Codemagic to build, without defining how it got there. The export now runs on the Mac, which is the official Godot path (Godot Docs, "Exporting for iOS": "You must export for iOS from a computer running macOS with Xcode installed"). The Linux headless export is an explicitly optional local verification step only — it must not block Phase 3 and is not an acceptance criterion for Phase 3 or the iOS pipeline; the pipeline acceptance test runs on macOS (architecture §10.3). The committed export preset carries a 10-character placeholder Team ID; the real Team ID is injected by CI from secrets (architecture §10.3).

**Alternatives considered:**
- GitHub Actions `macos-*` runners — fallback: same Mac dependency, more configuration. (macOS runners $0.062/min; Free-plan included compute usage is $12/month, ≈193 macOS minutes/month for a private repo — GitHub Docs, checked 25 Dec 2026.)
- Borrow/rent a Mac — fallback for a one-off build, not a pipeline.
- Buy a used Mac mini — only if the game earns it; not for the MVP.
- Skip iOS — rejected as a release plan; desktop builds are a testing fallback only (§10.6 of the architecture doc).

**Consequences:** $0 build cost within the free tier (~12 twenty-minute builds/month); the Apple Developer account ($99/year) is still required for TestFlight/App Store; the free tier was cut from 500 to 250 minutes in late 2026 — verified 25 Dec 2026 from codemagic.io/pricing, verify again at signup.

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

**Context:** Competitive integrity matters (Master Plan §4.3), but the player base starts at zero and the budget is ~$24/month for the VPS. Third-party anti-cheat SDKs cost money, add client complexity, and raise privacy questions.

**Decision:** **Server validation only** — authoritative simulation, speed/fire-rate/range/state validation, snap-back and kick for persistent violations, session tokens, and the report button with server match logs. No kernel-level anti-cheat, no client attestation, no hardware bans in the MVP.

**Alternatives considered:**
- Third-party anti-cheat SDK — rejected for the MVP: cost, client complexity, and no players to protect yet.
- Client-side cheat detection — rejected: a modified client can lie about its own checks; only the server's word counts.
- No validation (trust the client) — rejected: violates the Master Plan.

**Consequences:** Cheating by a determined attacker is possible but pointless (they can only lie about their own inputs, and the server validates those); collusion is handled by reports + logs, not by code. If cheating becomes a real problem after launch, the first step is log review — not an SDK purchase. Match tokens are single-use and bound to accounts (architecture §5.2), issued by Nakama only. **Correction to Revision 2.1:** that binding does not prevent a stolen token from being used to impersonate its own account (architecture §5.3, token-theft row) — single-use limits the attack to a race, and the residual risk is accepted for the MVP.

---

## Superseded records

None yet. When a decision changes, the old record stays here with a "Superseded by ADR-XX" note, and the new record states what changed and why.
