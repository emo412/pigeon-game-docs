# Architecture Risks and Open Decisions — Pigeon Multiplayer Game

**Document:** `Architecture-Risks-and-Open-Decisions.md`
**Date:** 25 December 2026 (Phase 2) — Revision 2.3 prepared 25 December 2026 (LOCAL ONLY — NOT YET PUSHED — awaiting user approval)
**Phase:** Phase 2 — Technical Architecture (In Progress — awaiting user approval of Revision 2.3)
**Companion documents:** `Technical-Architecture-v1.0.md` (v1.3, Revision 2.3), `Architecture-Decision-Records.md`
**Status:** DRAFT FOR REVIEW. Phase 2 is **not** Completed. Nothing in this document is a final decision until the user approves it. Revision 2.1 updates R2, R3, R9, AD-01, AD-06, AD-07, AD-11, and adds backlog item F-13 (ENet encryption, post-MVP). Revision 2.2 updates R2 (Linux export verification explicitly optional), AD-06 (same), and F-13 (corrected ENet residual risk: token theft / impersonation). Revision 2.3 changes no risk, decision, or backlog item; it specifies the token-secret provisioning and the results acknowledgement in the architecture document (§5.2, §4.5).

## 1. Risks

Likelihood and impact are rated Low / Medium / High **for the MVP** (not for a launched game with thousands of players). Owner is the phase that must resolve or retire the risk.

| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| R1 | **No Mac, no Apple Developer account.** An iPhone build cannot be produced, signed, or shipped without macOS + Xcode + the $99/year account, and none is on record. Mac ownership is unconfirmed. | High (it is the current state, not a chance) | **High — the only genuine architectural blocker** | Cloud Mac CI (Codemagic free tier) for builds; Apple Developer account created when TestFlight is near; desktop builds as a testing fallback only (§10 of the architecture doc). If no cloud-Mac path works, the game cannot ship on iPhone at all — say so plainly then, do not pretend otherwise. | Phase 2 (decision) → Phase 10 (account) |
| R2 | **Godot headless iOS export does not work on this VM.** The Linux export is a tested shortcut (2026 test, Godot 4.7.2), not an official feature. | Low | Low — the pipeline does not depend on it (Revision 2.1: Codemagic exports on the Mac, the official path), and the local verification step is now explicitly optional (Revision 2.2: not a Phase 3 gate, not an acceptance criterion) | Optionally verify in Phase 3 setup by running the export once; if it fails, or if it is skipped, nothing is blocked — the Codemagic build path is unaffected either way. | Phase 3 setup |
| R3 | **Godot version drift.** 4.8 stable was released 10 December 2026 (verified 25 Dec 2026); a 4.8.1 maintenance release may exist by Phase 3 setup, and export templates must match the editor exactly. | Medium | Medium — wrong templates = failed export | Pin the exact 4.8 patch version at setup; never upgrade mid-phase (ADR-01). Compatibility with 4.8 was checked against the official migration guide in Revision 2.1 (architecture §2.2). | Phase 3 setup |
| R4 | **iOS export regression in the pinned Godot version** (e.g. the Xcode 27 UIKit-scenes requirement). | Low | High — no iPhone build until fixed | Fallback to 4.6.2 (the UIKit-scenes floor per the 2026 guide); verify against the Godot release notes at setup. | Phase 3 setup |
| R5 | **Nakama self-host operations burden.** One developer + Muse runs upgrades, backups, monitoring, and incident response for Nakama + PostgreSQL + match servers. | Medium | Medium — an unpatched or unbacked-up server loses data or goes down | Docker Compose, nightly `pg_dump` (7-day retention), one tested restore before launch; keep the stack to one VPS so there is one machine to look after. | Phase 6 |
| R6 | **Single VPS = single point of failure.** If the VPS goes down, everything is down (no new matches, no reconnects). | Low | Medium for the MVP (few players); High after launch | Accepted for the MVP; scaling stage 1 (§11.5 of the architecture doc) splits match servers onto a second VPS when measured load demands it. | Phase 6 → post-launch |
| R7 | **Singapore latency from Dhaka is unverified.** The 150 ms tolerance (GDD §L.3) may have less margin than assumed if Dhaka→Singapore RTT is high. | Medium | Medium — affects feel, not function | Measure Dhaka→Singapore RTT in Phase 6 before committing to the region; if it is above ~80 ms, re-check the snapshot/interpolation budget (§4.3). | Phase 6 |
| R8 | **One headless Godot server cannot hold a full match at 30 Hz on shared 2–4 vCPUs.** | Low | Medium — match quality degrades | Load-test one full match (8 humans + 36 NPCs) on the target VPS in Phase 6; if it struggles, the first lever is the snapshot rate, then a larger VPS. | Phase 6 |
| R9 | **Codemagic free tier changes or disappears.** It was cut from 500 to 250 minutes/month in late 2026; the 250-minute tier was verified 25 Dec 2026 from codemagic.io/pricing. | Medium | Low — pay-as-you-go is $0.095/min (≈$1.90 per 20-minute build) | Verify the free tier at signup; budget for pay-as-you-go builds (≈$10–30/month at heavy use) rather than assuming $0 forever. | Phase 3 |
| R10 | **Apple App Store review rejects or delays the game.** (Account, guidelines, screenshots, description — a process risk, not a technical one.) | Low | Medium — launch slips | Submit early via TestFlight; keep the MVP free of store, ads, and chat (fewer review triggers); treat review as a Phase 11 task, not a surprise. | Phase 11 |
| R11 | **Scope creep disguised as architecture.** The most common failure of this phase: building for millions of players before the core game works. | Medium | Medium — months lost to infrastructure nobody uses | The scaling path (§11.5) is trigger-based and measured; nothing above stage 0 is built before its trigger. The user instruction for this phase (DONE > PERFECT) is the guardrail. | Every phase |
| R12 | **Device-ID auth has no account recovery.** Lose the device, lose the account (until Apple Sign-In arrives post-MVP). | Medium (phones get lost/stolen — the user's own phone was stolen before) | Medium for affected players; Low for the game | Stated openly in the architecture doc (§6.1, §14.4); Apple Sign-In is the post-MVP fix, not a surprise. | Post-MVP |

## 2. Genuine architectural blockers

Only one item in this phase is a genuine blocker — something without which a later phase cannot proceed at all:

| # | Blocker | Blocks | What unblocks it |
|---|---|---|---|
| B-1 | **No Mac / Xcode / Apple Developer account** (Risk R1) | iOS build, signing, TestFlight, App Store (Phases 10–11) | Either (a) cloud Mac CI + Apple Developer account ($99/year), or (b) access to a Mac. **Does not block Phases 3–9** — greybox, systems, NPCs, networking, and the match server are all built and tested without a Mac. |

Everything else in this document is a decision, a risk, or a proposal — not a blocker. If a future review calls something else a blocker, it must name the phase it blocks and the exact unblocking action, as above.

## 3. Open decisions

Each decision names the phase it blocks (if any) and a recommendation. None is decided until the user approves it.

| # | Decision | Options | Recommendation | Blocks |
|---|---|---|---|---|
| AD-01 | **Godot version pin** (exact patch version) | A. 4.8.x (latest stable; 4.8 released 10 Dec 2026). B. Latest stable at Phase 3 setup (same as A unless a newer stable lands). C. 4.7.2 (fallback if 4.8.x has an export regression). | **B** — pin at setup; 4.8.x is the default (check for a 4.8.1 maintenance release at setup). Never use a beta. | Phase 3 setup |
| AD-02 | **Bundle ID** | A. `me.masum-emo.pigeon`. B. `com.masumemo.pigeon`. C. Other (user picks). | **A** — matches the existing domain (masum-emo.me) and the developer identity. Do not register until Phase 2 is approved. | Phase 3 (export preset needs it) |
| AD-03 | **Nakama vs headless-only fallback** | A. Nakama + headless Godot server (recommended stack). B. Headless Godot server only (no Nakama; accounts/matchmaking hand-rolled). | **A** — Nakama is the Master Plan's named candidate and removes months of backend work. B is the fallback if Nakama self-hosting proves unworkable in Phase 6. | Phase 6 |
| AD-04 | **Server region** | A. Singapore (Hetzner SIN1). B. Europe (Hetzner FSN1/NBG1). C. DigitalOcean Singapore. | **A** — closest to Dhaka; verify Dhaka→Singapore RTT in Phase 6 (Assumption AS-1). | Phase 6 |
| AD-05 | **Minimum iPhone model** | A. iPhone 11 (2019) or newer. B. iPhone XR/XS (2018) or newer. C. iPhone 12 Pro only (test device = minimum). | **A** — a 2019 floor keeps the Mobile renderer viable and the test device comfortably above the floor; confirm with Phase 10 performance tests. | Phase 10 (performance validation) |
| AD-06 | **CI provider for iOS builds** | A. Codemagic (free tier). B. GitHub Actions macOS runners. C. Borrowed/rented Mac. | **A** — free tier, least configuration, mobile-first. B is the fallback. Pipeline shape fixed in Revision 2.1: Codemagic runs the export on the Mac (architecture §10.3). Linux export verification is explicitly optional — not a Phase 3 gate, not an acceptance criterion (Revision 2.2). | Phase 3 (first device build is Phase 10, but the pipeline is proven in Phase 3) |
| AD-07 | **VPS provider** | A. DigitalOcean Singapore Basic ($24/month, 4 GiB / 2 vCPU). B. Hetzner Singapore CPX22 (~€27/month). C. Fly.io. | **A** — cheapest verified option at equivalent specifications in Singapore (2 vCPU / 4 GB: DigitalOcean $24/month vs Hetzner CPX22 ~€27/month); verify exact plan/price/availability at order time. **Correction to v1.0:** the Hetzner CX22-class recommendation was withdrawn — CX22 is deprecated and the CX line is not offered in Singapore. | Phase 6 |
| AD-08 | **Server tick / snapshot rates** | A. 30 Hz tick / 15 Hz snapshots (recommended). B. 30 Hz / 20 Hz. C. 60 Hz tick / 30 Hz snapshots. | **A** — fits the 150 ms tolerance with margin at the lowest bandwidth; raise only if Phase 6 testing shows lag. | Phase 6 (validate, not decide) |
| AD-09 | **Leaderboard scope for the MVP** | A. One all-time leaderboard. B. No leaderboard in the MVP. C. Seasonal leaderboard. | **A** — one all-time board costs nothing extra in Nakama and gives the MVP a reason to replay; ranked/seasonal is post-MVP. | Phase 6 |
| AD-10 | **Backup destination** | A. Provider object storage. B. This VM's home directory (stopgap). C. A second VPS. | **A** — object storage is the durable answer; B is acceptable only until the first launch, never as the long-term backup. | Phase 6 |
| AD-11 | **Apple Developer account timing** | A. Create when TestFlight is near (Phase 10). B. Create now. | **A** — $99/year buys 12 months; creating it now burns months before there is anything to test. The Team ID question is resolved separately: the committed export preset carries a 10-character placeholder; the real Team ID is injected by CI from secrets (architecture §10.3). | Phase 10 |
| AD-12 | **Working title for the bundle and store listing** | A. "Coovert Ops" (GDD recommendation). B. "Pigeon Protocol". C. "Flock & Dagger". D. Other. | **A** — the GDD's recommended title; the bundle ID (AD-02) does not depend on it, so the title can change later without re-registering anything. | Phase 10 (store listing) — not a technical blocker |

## 4. Future-fix backlog (known imperfections — DONE > PERFECT)

These are known non-critical issues carried forward deliberately. Each is revisited when implementation or testing demonstrates a correction is necessary — not polished now. None blocks Phase 3.

| # | Item | Source | Revisit when |
|---|---|---|---|
| F-1 | **NPC replacement entry visibility.** A replacement NPC "wanders in from off-map" (§G.8) — if players see it enter, the entry itself becomes a tell. | GDD §G.8 | Phase 5 (full NPC AI): define entry points and check whether entry is observable. |
| F-2 | **Scope glint (0.5 s) vs scope-in (0.6 s).** The glint ends 0.1 s before the scope is fully in — the timing may feel off. | GDD §F.2.4, §F.7 | Phase 3 playtest: verify the feel; adjust the glint duration, not the scope-in time, first. |
| F-3 | **"12 pixels" readability minimum (§I.9) is unverified on real devices.** It is a design number, never measured. | GDD §I.9 | Phase 7/10: measure pigeon readability on the iPhone 12 Pro at gameplay distance. |
| F-4 | **Tick/snapshot rates are proposals, not requirements.** 30 Hz / 15 Hz may prove too slow or unnecessarily fast. | Architecture §4.3 (AD-08) | Phase 6: measure feel and bandwidth in real matches; adjust the snapshot rate first. |
| F-5 | **Lobby extension vs Nakama ticket expiry.** The GDD's 30 s + 30 s extension + cancel flow must map onto Nakama matchmaking ticket lifetimes — the exact mapping is not designed here. | GDD §C.2 | Phase 6: implement the matchmaking flow and confirm ticket behaviour. |
| F-6 | **Dormant pigeon vs NPC replacement count.** If a disconnected human's pigeon is dormant and un-targetable, the NPC replacement rule must not count it as a missing NPC. Edge case, untested. | GDD §C.7, §G.8 | Phase 6: test a disconnect mid-match and confirm NPC counts. |
| F-7 | **GDD specifies no auth method.** Device-ID auth is decided here (ADR-10), not in the GDD. If the user wants a different auth, the GDD and this document must change together. | GDD (silence) | User approval of Phase 2 (ADR-10). |
| F-8 | **Minimum iPhone model undecided** (AD-05). The Mobile renderer choice assumes a modern floor; an older floor would force the Compatibility renderer. | Architecture §2.3 | Phase 10 performance tests. |
| F-9 | **Dhaka→Singapore latency unverified** (Assumption AS-1). The whole hosting choice leans on it. | Architecture §9.2 | Phase 6: measure RTT before committing to the region. |
| F-10 | **Codemagic free tier already shrank once (500 → 250 minutes).** It may shrink again or disappear. | Architecture §10.3 (Risk R9) | Phase 3 signup: confirm the tier; budget for pay-as-you-go if it changes. |
| F-11 | **No analytics, no crash reporting in the MVP.** The team will not know why players leave or what crashes, until volume justifies the tooling. | Architecture §8.5 | Post-launch, when player volume makes the blind spot expensive. |
| F-12 | **The allocator (Phase 6a) is a small HTTP service + fixed pool, not a platform.** Concurrent-match capacity is manual. | Architecture §4.4/§4.5 | When matches queue: grow the pool by hand first; dynamic allocation only after that proves insufficient. |
| F-13 | **ENet match traffic is unencrypted.** No TLS/DTLS in ENet. **Correction to Revision 2.1:** the original justification ("tokens are single-use and bound to accounts") was wrong — a stolen token can be replayed within its 15-minute window to impersonate its own account; single-use limits this to a race, it does not prevent it (architecture §5.3, token-theft row). Residual risk accepted for the MVP: an attacker who wins the race impersonates the victim for that match. | Architecture §4.2, §5.3 | Post-MVP: add DTLS/encryption (the real fix) if warranted. Not a Phase 6 item. |

## 5. What Phase 2 did not decide

For the record — these are **not** decisions in this phase, and no later phase may treat them as decided:

- The five gameplay baselines (4–8 players, 5:00 matches, +100/−50, Seedshot) — still PROPOSED — AWAITING USER APPROVAL.
- The working title (GDD OD-01) and the bundle ID (AD-02) — proposed, not registered.
- The exact Godot patch version (AD-01) — pinned at Phase 3 setup.
- The server region (AD-04), VPS provider (AD-07), and CI provider (AD-06) — recommended, not ordered. Nothing has been bought, no account has been created, no server has been provisioned. The VPS recommendation changed in Revision 2.1 (DigitalOcean primary, Hetzner CPX22 fallback) — still PROPOSED, not ordered.
- Any Phase 3 work — explicitly not started.
