# Game Design Document — GDD v1.0
## iPhone-first 3D Multiplayer Pigeon Game — Phase 1

**Document:** `GDD-v1.0.md` (complete)
**Date:** 25 December 2026 (Revision 3)
**Phase:** Phase 1 — Game Design Document (In Progress — awaiting user review and approval)
**Source of truth:** `Pigeon_Game_Master_Project_Plan_v1.md` (v1.0)
**Evidence base:** `Phase-0-Capability-and-Environment-Audit-2026-12-25.md` (corrected 25 Dec 11:47); reference video inspected in Phase 0 (38.87 s screen recording of a *Pigeon Agents* social post — broad inspiration only, nothing copied)
**Status:** DRAFT FOR USER REVIEW. Phase 1 is **not** Completed. Nothing in this document is final until the user approves it.

---

## How to read the labels in this document — read first

- **APPROVED** — a design decision already fixed in the Master Project Plan §3. Do not change it without an explicit user decision recorded in the Decision Log. The approved decisions are: every human participant controls a pigeon; AI-controlled NPC pigeons coexist with human-controlled pigeons; players identify and eliminate human-controlled pigeons; correctly eliminating a human earns positive points; eliminating an NPC/innocent pigeon incurs a penalty; third-person camera during normal movement and first-person/scope camera while aiming; build greybox first, systems next, polish later; one phase at a time with user approval before advancing.
- **PROPOSED — AWAITING USER APPROVAL** — a recommendation in this document. It is **not** approved, decided, or confirmed. Every proposed number carries this label on first use **and** in every table or summary where the number is stated.

## The five baseline proposals — none is user-approved yet

The user confirmed on 25 Dec 2026 that the following five rules are acceptable as design **proposals only**. They are labelled **PROPOSED — AWAITING USER APPROVAL** throughout this document, the Open Decisions document, and the MVP Scope document, and are never presented as approved.

| # | Baseline rule | Status |
|---|---|---|
| 1 | Human players: min 4, recommended 6, max 8 | PROPOSED — AWAITING USER APPROVAL |
| 2 | Match length: 5:00 match timer | PROPOSED — AWAITING USER APPROVAL |
| 3 | Correct elimination: +100 points | PROPOSED — AWAITING USER APPROVAL |
| 4 | NPC / innocent elimination: −50 points | PROPOSED — AWAITING USER APPROVAL |
| 5 | MVP elimination tool: "Seedshot" pellet launcher (8s cooldown, 30m range, 2.5x scope) | PROPOSED — AWAITING USER APPROVAL |

## Canonical numbers — single source for this GDD

Every section uses exactly these numbers. If any section appears to differ, this table governs and the difference is an error to report.

| Rule | Canonical value | Status |
|---|---|---|
| Human players | min 4, recommended 6, max 8 | PROPOSED — AWAITING USER APPROVAL |
| NPC pigeons | 24 (4 humans), 30 (6 humans), 36 (8 humans) | PROPOSED — AWAITING USER APPROVAL |
| Lobby / intro / match | 30s lobby, 15s spawn/intro, 5:00 match timer | PROPOSED — AWAITING USER APPROVAL |
| Win | First to 300 points, or highest score at timer; tie-break most correct → fewest wrong → earliest last correct | PROPOSED — AWAITING USER APPROVAL |
| Scoring | Correct +100; wrong NPC −50; streak +25 per consecutive correct beyond the first; no assist in MVP | PROPOSED — AWAITING USER APPROVAL |
| Seedshot | 1 shot per 8s cooldown; range 30m; scope 2.5x zoom, 0.6s scope-in; hipfire spread 8°, scoped spread 1.5°; no ammo limit; no firing while flying/gliding/scurrying; movement while scoped 1.0 m/s; scope glint 0.5s; scope re-entry delay 0.3s; no aim assist in MVP | PROPOSED — AWAITING USER APPROVAL |
| Movement | Walk 2.2 m/s; scurry 3.8 m/s at full joystick deflection; flight 7 m/s; flight stamina 6s, recharge 4s on ground/perch; takeoff via Fly button after 1s run-up on ground or instant from perch; hold Fly to flap, release Fly to glide (re-press to resume flapping while stamina remains; stamina empty → glide automatically — §E.3 state machine); turn 180°/s ground, 120°/s air; acceleration 0.4s | PROPOSED — AWAITING USER APPROVAL |
| Respawn / grace | Respawn 5s after elimination at random spawn; 3s spawn grace (cannot be eliminated, cannot eliminate); no permanent elimination in MVP | PROPOSED — AWAITING USER APPROVAL |
| Disconnect | 30s reconnect grace; dormant pigeon cannot be eliminated (the server raycast ignores it — a shot at one counts as a miss, with no message); removed after 30s; a player marked "Left" keeps their score but cannot rank 1st; no backfill; no spectator rejoin | PROPOSED — AWAITING USER APPROVAL |
| Listen cue | Online version only — no LISTEN button in the prototype HUD (§N.2 row 24). Hold max 3s, 5s cooldown, direction-only arc toward the nearest cooing bird, cannot move while listening; LISTEN button on the left edge above the joystick; ground/perched only, not while scoped or flying | PROPOSED — AWAITING USER APPROVAL |
| MVP map | "Rooftop Row", 70m × 50m, 3 rooftops + street level, 8 spawn points, 4 seed-pile zones, 3 water points (Roof A tank drip, street puddle, Roof B ledge drip), 12+ perch points; sightlines capped at 30m | PROPOSED — AWAITING USER APPROVAL |
| Latency design target | Tolerates up to 150ms (design level; architecture is Phase 2) | PROPOSED — AWAITING USER APPROVAL |
| NPC replacement | An eliminated NPC is replaced after ~10s by a new NPC wandering in from off-map, capped at the starting count, so the NPC population and the hiding ratio do not decay over a match (see §G.8) | PROPOSED — AWAITING USER APPROVAL |
| Orientation | Matches are landscape-only; orientation locks when a match starts and rotating the phone mid-match does nothing. Menus work in portrait or landscape | PROPOSED — AWAITING USER APPROVAL |
| Score floor | No floor at zero — a match score can go negative (see §H.1) | PROPOSED — AWAITING USER APPROVAL |
| Human : NPC ratio | 1 human in 7 birds at 4 players (14.3%), 1 in 6 at 6 players (16.7%), 1 in 5.5 at 8 players (18.2%). The ratio is close but NOT constant — identification gets slightly easier in larger lobbies. These are shares of the whole flock, including the shooter; the probability that a random shot hits another human is lower (3/27 = 11.11%, 5/35 = 14.29%, 7/43 = 16.28% — see §C.1) | PROPOSED — AWAITING USER APPROVAL |

## Cross-document consistency — reconciliation log

**Revision 1 (assembly, 25 Dec 2026).** Two contradictions were found in Part 1 summaries and fixed to match Part 2 §F: hipfire allowed with 8° spread (R-1), and movement while scoped 1.0 m/s (R-2). Takeoff was clarified (R-3): the Fly button initiates takeoff; 1s run-up on the ground, instant from a perch.

**Revision 2 (25 Dec 2026) — the R-2 claim above was WRONG, and the assembly check was incomplete.** The second review found that stationary-while-scoped wording survived in §§D, I, J.5, and O.2, and that the claim "No section uses a different number for the same rule" was false: §§C.7/L.5 (disconnect 30s vs 10s), §§C.2/J.3 (lobby 30s vs 60s + Ready), §§H.4/M.3 (two XP systems), §K.2 (scope-in 0.2s vs 0.6s), and §O.6 (all 8 UD cross-references wrong) all contradicted each other.

1. **Scoped movement:** one rule everywhere — 1.0 m/s, walk only, joystick capped (§F.2.4). Fixed in §§D, I.2, J.5, O.2.
2. **Kill feed:** removed from §F entirely. MVP feedback is private only (shooter + eliminated player); bystanders see only a distant feather puff and thud (§J.6). Any post-MVP feed must be anonymous — no names (§N.3).
3. **Disconnect:** one rule everywhere (§C.7 shape) — 30s reconnect grace; dormant pigeon cannot be eliminated (raycast ignores it, shot counts as a miss, no message); removed after 30s; "Left" keeps score but cannot rank 1st; no backfill; no spectator rejoin. Fixed in §§L.5, N.2, and OD-16.
4. **Lobby:** one design everywhere (§C.2 shape) — 30s countdown, one 30s extension, cancel if still <4, no Ready button, server starts the match, 15s spawn/intro. The 60s queue / Ready / 15s / 3-2-1 flow is deleted. Fixed in §§J.3, N.2.
5. **XP:** one formula everywhere (§H.4) — XP = match score (floored at 0), flat 100 XP per level. §M.3 now cross-references §H.4; the +5 win bonus is deleted; the post-MVP daily first-win bonus stays +50 XP (§H.6).
6. **Cosmetics:** one policy — NPCs draw from the same cosmetic pool as players at the same rates (§G.8, §M.2), so no cosmetic can identify a human. The "deliberate trade-off" sentence is deleted. Starter tints unified to Grey-blue / Warm brown / Pale cream everywhere (§§H.5, M.2, M.5).
7. **Listen:** fully defined — LISTEN button (left edge above joystick), HUD position and cooldown display, ground/perched only, classification Essential for first online playable version (§§D.5, J.4, J.5, N.2).
8. **Drinking:** fully defined — 3 water points named on the map (Roof A tank drip, street puddle, Roof B ledge drip), context DRINK button within 1.5m, 2s head-dip (§§E.6, I.1, J.4, J.5).
9. **Orientation:** one rule — matches are landscape-only (locked at match start); menus work in portrait or landscape (§§A.3, J.1, J.2).
10. **NPC population:** ratios corrected with real arithmetic — 1 in 7 (4 players), 1 in 6 (6 players), 1 in 5.5 (8 players); the ratio is close but NOT constant (§C.1). NPC replacement rule added (§G.8): an eliminated NPC is replaced after ~10s, capped at the starting count. Pile allocations now given for all three counts (24: 8/6/6/4; 30: 10/8/7/5; 36: 12/10/8/6). Flock size corrected to 4–12 per pile; density cap corrected to 14 in a 5m radius.
11. **Scope timing:** scope-in 0.6s everywhere (§K.2, §O.4 fixed from 0.2s); the 0.3s scope re-entry delay is now stated in §F.2.4 as well as §J.5.
12. **Peck/perch bands:** one band each — peck bout 2–6s containing 3–8 pecks; perch stay 8–20s (§§D.3, D.6, G.3).
13. **Scoreboard:** one rule — own score + leader's number only (§J.4); full standings only on the results screen. Fixed in §B.2.
14. **Leaver ranking:** the §C.7 rule (a player marked "Left" cannot rank 1st) is now also stated in §H.3.
15. **Death-cam:** direction only, no shooter name (§C.8, §D.9). Names appear only on the post-match results screen.
16. **Grace-fire:** a shot at a graced bird (shooter or target in grace) resolves exactly as a miss, with no distinguishing feedback (§§F.6, C.4).
17. **Spawn points:** raised from 6 to 8 (one per human at maximum lobby size), 3 street / 2 Roof A / 2 Roof B / 1 Roof C (§§C.4, I.1).
18. **Labels:** the "in spirit" approval wording (§D.1), the "constraint: iPhone-first" approval wording (§J.1, §N.5), and the "Master Plan §4.5" approval wording (§K.6) removed or relabelled — none of those is a §3 approved decision. Camera cross-references corrected from A.6 to A.2.
19. **Controls:** one name per control — Seedshot button (not "Fire button"), Fly button (not "Takeoff control"); run = full joystick deflection (no "hold-to-run", no Run button); double-tap joystick takeoff deleted (Fly button only); Rest is automatic after 3s with no movement input; Pause button added to the HUD (§J.4).
20. **Cooing:** humans never coo (no Coo control); only NPCs coo, so a cooing bird is an NPC (§§D.6, K.3). The old advice for humans to "coo randomly" is deleted.
21. **Open Decisions:** §O.6 cross-references corrected to the real OD headings (UD-1→OD-02, UD-2→OD-04+OD-07, UD-3→OD-05+OD-06, UD-4→OD-08, UD-6→OD-07); new decisions added for disconnect (OD-16), NPC respawn (OD-17), tie-breaks (OD-18), fall damage (OD-19), minimap (OD-20), the no-labels rule (OD-21), score floor (OD-22), Listen inclusion/placement (OD-23), cosmetic policy (OD-24), match cancellation (OD-25), reporting scope (OD-26), and respawn camping (OD-27).
22. **MVP inventory:** §N.2 and MVP-Scope.md rebuilt from one identical 37-row inventory (36 MVP features + 1 post-MVP cosmetic store). The three N.2 duplicate rows are deleted; Listen, scope glint, touch controls, and latency are present in both documents; the three classification mismatches (streak, respawn, main menu) are resolved.
23. **Phase scope:** Phase 3 placeholder subsets are now defined — 12 placeholder animation states (§E.7) and the 5-state greybox NPC (§G.2); the finished 16-state animation set is Phase 4 and the full 8-state NPC AI with the 10-second test is Phase 5; online multiplayer implementation stays in Phase 6.

**Revision 3 (25 Dec 2026) — ChatGPT review, verdict CHANGES REQUIRED.** Four findings, all fixed in this revision:

1. **Flight / glide state machine:** §E.3 said hold = glide and release = end glide; §J.5 said hold = flap and release = glide — the same input meant opposite things in different sections. One canonical state machine now governs (§E.3, transitions 1–11): press Fly to take off (1 s run-up on ground, instant from perch); hold Fly = powered flight; release Fly = glide; re-press mid-glide = resume flapping while stamina remains; stamina empty → glide automatically whatever the button does; holding with empty stamina has no effect; landing is automatic (range + shallow angle, 0.5 s recovery); out-of-bounds → auto-glide, a separate non-steerable recovery state. Fixed in §§E.3, J.5, I.8, the canonical Movement row, and §N.2 row 3 / MVP-Scope row 3 notes. No numbers changed (7 m/s, 6 s stamina, 4 s recharge).
2. **Random-target probabilities:** the GDD used the human share of the whole flock as the random-hit probability, wrongly including the shooter's own pigeon. Corrected everywhere to the targetable population (all birds minus the shooter): 3/27 = 11.11% (4 players), 5/35 = 14.29% (6), 7/43 = 16.28% (8); expected values −33.33 / −28.57 / −25.58 points per random shot at +100/−50. The (A) flock share vs (B) random-target probability distinction is now defined in §C.1 and used correctly in §F.2.8 and §F.2.10. Scoring values unchanged.
3. **Listen classification:** Listen was online (row 24) but also listed in the prototype touch controls (row 15) and the prototype HUD (row 16, Listen cooldown). Resolved as online-only: removed from §N.2 rows 15–16 and MVP-Scope rows 15–16; §D.5, §J.4, and §J.5 now state the LISTEN button appears in the online HUD only. Phase 3 scope is not expanded — no new feature was added to the prototype.
4. **Progress Ledger:** updated with the 12:56 ChatGPT verdict (CHANGES REQUIRED), the repository's public visibility (verified 12:52 by an anonymous read of the repo page), resolution of the ChatGPT 404 blocker (it was private; it is now public), and the commit history (9e273b12, 15a8c1aa, plus this revision's commit).

The earlier claim that the assembly check found "no other numerical contradictions" is withdrawn. The checks actually performed for Revision 2 are listed in `Pigeon_Game_Phase_1_Revision_Report.md`.
No engine, backend, server architecture, or hosting provider is selected in this document. Those belong to Phase 2.

---

## A. Game identity

### A.1 Working title — recommendation

**Recommended working title: "Coovert Ops" — PROPOSED — AWAITING USER APPROVAL.**

Rationale:
- It is a single, memorable pun on "covert ops" and "coo" (the pigeon call). It says the genre in the name: you are a secret agent, and you are a pigeon.
- It is short enough to read at a glance on an iPhone home screen and App Store listing, and it works as a spoken word ("Coovert Ops") without needing an explanation.
- It does not copy the reference game's title, branding, or wording. *Pigeon Agents* (the Steam game in the reference video) is a different name for a different game; "Coovert Ops" is an original identity built for this project.
- It leaves room for a subtitle or season naming later (e.g. "Coovert Ops: Rooftop Season") without changing the core brand.

**Alternatives — all PROPOSED — AWAITING USER APPROVAL, in order of preference after the recommendation:**

| Title | Why it works | Risk / drawback |
|---|---|---|
| **Pigeon Protocol** | Sounds like a spy dossier; "protocol" implies rules, deduction, and a hidden order. Serious tone. | Slightly formal; less playful, less immediately funny than "Coovert Ops". |
| **Flock & Dagger** | Pun on "cloak and dagger"; captures flock + hidden weapon in two words. | "Dagger" implies a blade, which does not match the Seedshot pellet tool; could mislead about combat. |
| **Undercover Coo** | Direct, cute, instantly explains the fantasy (undercover + coo). | Weaker as a brand; reads more like a tagline than a title. |
| **Rooftop Rooks** | Alliterative, place-specific (rooftops = the MVP map), "rook" is both a bird and a chess piece (strategy). | "Rook" is a crow, not a pigeon — ornithologically wrong, and confusing if a player knows birds. Ties the title to one map, which is a problem when forest/desert/island maps arrive. |

**Decision required from the user:** approve "Coovert Ops", pick an alternative, or supply a different title. Until then, this draft uses "Coovert Ops" as the working title only.

### A.2 Genre and core concept

- **Genre:** 3D social-deduction / hidden-role shooter — a short-form, real-time "spot the human among the flock" game. Not a battle royale (no shrinking zone, no looting), not a traditional deathmatch (kills are not the point — *correct* kills are), and not a party quiz game (the deduction is done by watching movement, not by voting).
- **Core concept (one sentence):** You are a pigeon. So is everyone else — or so it seems. Hide among the flock, watch for the one bird that moves like a person, and take it out before it takes you out. Every wrong shot costs you.
- **Approved core loop (APPROVED — Master Plan §3):** every human participant controls a pigeon; AI-controlled NPC pigeons coexist with human-controlled pigeons; players observe pigeon behaviour and try to identify which pigeons are controlled by other human players; players aim and eliminate suspected human-controlled pigeons; correctly eliminating a human player earns positive points; eliminating an NPC/innocent pigeon incurs a negative score or penalty.
- **Camera (APPROVED — Master Plan §3):** third-person camera during normal movement; first-person/scope camera while aiming.

### A.3 Target audience

**Target audience: ages 13+, casual-competitive players on iPhone — PROPOSED — AWAITING USER APPROVAL.**

- **Age 13+ (PROPOSED — AWAITING USER APPROVAL):** the game has no gore, no realistic weapons, and no voice chat with strangers in the MVP (see §C.6 and §D). A 13+ rating fits a cartoon pigeon game with mild cartoon elimination (a puff of feathers, a bird fluttering away — see §F in the full GDD, Part 2). The final age rating is an App Store decision in Phase 11, not a design decision here; 13+ is the design target so that content, chat, and monetisation choices stay consistent with it.
- **Casual-competitive:** matches are short (see §C), the rules can be learned in one match, and a single good spot can win a round — but the skill ceiling is real (reading behaviour, timing a shot, managing the 8-second cooldown). The audience is a player who likes *Among Us*-style suspicion and *hidden-role* tension, but wants a 3D, real-time, skill-based version rather than a discussion/voting game.
- **iPhone-first:** the primary device is an iPhone held in landscape for matches (orientation locks once a match starts); menus work in portrait or landscape with two thumbs (see §J in the full GDD, Part 3). The game must be readable on a phone screen at arm's length, playable in short sessions (one match on a bus, in a queue), and respectful of battery and heat. Desktop play is a development stand-in only (Phase 0, §4.2); it is not the target experience.
- **Who it is NOT for (by design):** players looking for a realistic military shooter, a long (20+ minute) match, or a game where the fastest trigger finger always wins. If a player wants to win by shooting everything that moves, the −50 penalty (PROPOSED — AWAITING USER APPROVAL) is designed to punish exactly that.

### A.4 Core player fantasy

**You are the only pigeon in the flock who knows the secret — and so is everyone hunting you.**

The fantasy has two halves, and a good match makes the player feel both in the same minute:

1. **The spy:** you are an undercover agent in a grey feather coat. You must act like an ordinary pigeon — peck, waddle, perch, blend in — while your eyes never stop moving. Every bird near you could be the enemy. The thrill is not the shot; it is the moment *before* the shot, when you are suddenly sure.
2. **The prey:** every other human is watching you the same way. The moment you break cover — a too-straight walk to a vantage point, a too-eager turn toward a sound — you become the target. The thrill is getting away with it: pecking innocently while the scope sweeps past you.

This is why the game is a pigeon game and not a human game. A pigeon flock is the perfect cover: dozens of nearly identical birds, all doing nearly the same thing, in a place (a rooftop) where a bird doing something slightly odd is the only clue that matters.

### A.5 Unique selling proposition (USP) — vs. the reference game

The reference video shows *Pigeon Agents* (Steam, free, PC). This game takes only the **broad idea** — hide among pigeons, spot the human — and builds a different game. Nothing from *Pigeon Agents* is copied: no assets, UI, audio, branding, code, map, or weapon is reused. The differences that define this game's identity are:

| Dimension | *Pigeon Agents* (reference, as observed in Phase 0 §2) | This game ("Coovert Ops", working title) |
|---|---|---|
| Platform | PC / Steam | **iPhone-first**, touch controls, short sessions |
| Match shape | Up to 8 players (per its overlay); exact duration/scoring not legible in the video | 4–8 humans (PROPOSED — AWAITING USER APPROVAL), 5:00 timer (PROPOSED — AWAITING USER APPROVAL), first to 300 points or highest score (PROPOSED — AWAITING USER APPROVAL) |
| Elimination | Multiple weapons, destructible scenery, binoculars (per its overlay) | **One** MVP tool — the Seedshot pellet launcher (PROPOSED — AWAITING USER APPROVAL) — so balance and skill are about *identification*, not loadout |
| Identification | Observation of the flock (per its overlay) | A designed tell system: 8+ documented tells with reliability ratings, deliberate NPC "suspicious" variation, and a limited Listen cue (see §D) |
| Scoring | Not legible in the video; not assumed | Explicit, testable scoring: +100 / −50 with a streak bonus (PROPOSED — AWAITING USER APPROVAL) |
| Tone | Low-poly PC social-deduction game | Original, bright, readable iPhone art direction; cartoon, non-gory elimination (feather puff) |
| Competitive integrity | Not visible in the video | Server-authoritative scoring is a design requirement (Master Plan §4.3); client-reported scores are not trusted |

**USP in one line:** the only iPhone-first, touch-native, short-match hidden-role game where the skill is *reading a flock of pigeons* — not aiming fastest, not owning the best weapon, and not talking the loudest.

### A.6 Intended match experience (one paragraph)

A match should feel like five minutes of pleasant paranoia. You drop onto a sunny rooftop among thirty-odd pigeons, and for the first thirty seconds nothing happens — you peck, you waddle, you watch. Then you notice it: one bird crossed the roof in a straight line while every other bird wandered, or one bird stopped pecking the instant you looked at it. Your pulse goes up. You drift closer, pretending to forage, raise the scope for a heartbeat, and take the shot — and either the bird bursts into a feather puff and +100 blooms on your screen (PROPOSED — AWAITING USER APPROVAL), or it was an innocent and −50 stings (PROPOSED — AWAITING USER APPROVAL) while the real enemy, somewhere in the flock, has just learned exactly where you are. The last minute is faster, louder, and riskier: leaders hunt, trailers gamble, and the winner is usually the player who stayed patient the longest, not the one who shot the most.

---

## B. Core gameplay loop

This section describes the complete player experience, step by step, from entering a match to the post-match screen. Approved decisions are marked APPROVED; everything else is a proposal.

### B.1 Loop overview (one match)

```
Main menu → Quick Play → Lobby (30s) → Spawn / Intro (15s)
  → Blend & Observe → Identify → Aim (scope) → Eliminate (or hold fire)
  → Score +100 / Penalty −50 (PROPOSED — AWAITING USER APPROVAL) → Respawn / continue
  → Match ends (300 pts or 5:00 timer) (PROPOSED — AWAITING USER APPROVAL) → Results → Play again / Menu
```

The loop is a **suspicion loop**, not a suspicion loop. The most common action in a match is *watching*, not shooting. The 8-second Seedshot cooldown (PROPOSED — AWAITING USER APPROVAL) enforces that: a player who shoots on every suspicion will spend most of the match on cooldown and in negative score.

### B.2 Step-by-step player experience

**Step 1 — Entering a match.**
From the main menu the player taps **Quick Play**. There is no server browser, no room code, and no party system in the MVP (party play is post-MVP — see §C.6). The game places the player in a lobby with other queued players. The lobby shows a simple roster (player count, a 30-second countdown) and a "how to play" hint line. The player cannot choose a map in the MVP — there is one MVP map (see §I in the full GDD, Part 3). Lobby timing is defined in §C.2.

**Step 2 — Spawning as a pigeon.**
When the match starts, each human spawns as a pigeon at one of 8 spawn points on the rooftop map (see §C.4). The spawn/intro period is **15 seconds** (PROPOSED — AWAITING USER APPROVAL): NPC pigeons are already on the roof, foraging and wandering, so the humans arrive *into* a living flock rather than onto an empty roof. During the intro the player can move and look but the match timer has not yet started and no elimination is possible. This gives every player the same fair chance to find cover in the flock before anyone can shoot.

**Step 3 — Blending into the flock (the default state).**
For most of the match the player is *pretending to be an NPC*. The player walks, pecks, perches, and drifts with the flock (movement is specified in §E in the full GDD, Part 2). There is no "blend" button and no disguise meter — blending is a *behaviour*, not a power. A player who stands still in the open is as suspicious as a player who sprints. The skill is to do what NPCs do, when NPCs do it, in the places NPCs do it — while still positioning for a shot.

**Step 4 — Observing and identifying.**
The player watches other pigeons for tells (see §D). Observation is done in third person while moving, and through the scope while aiming (APPROVED — third-person movement, first-person/scope aiming). The player may also use the **Listen** cue (PROPOSED — AWAITING USER APPROVAL, see §D.5) — a limited, hold-to-hear proximity cue. There are no name tags, coloured outlines, or icons over human pigeons in the MVP (see §D.7). Identification is a judgement call, and a wrong judgement costs 50 points (PROPOSED — AWAITING USER APPROVAL).

**Step 5 — Aiming and attempting elimination.**
When the player believes they have found a human, they raise the scope: the camera switches to first-person/scope view at **2.5x zoom** with a **0.6-second scope-in** (PROPOSED — AWAITING USER APPROVAL). The player aims and fires the Seedshot — one pellet, one shot per **8-second cooldown** (PROPOSED — AWAITING USER APPROVAL), effective to **30 metres** (PROPOSED — AWAITING USER APPROVAL). There is no ammo limit in the MVP (PROPOSED — AWAITING USER APPROVAL); the cooldown, not ammunition, is the limiter. Hit detection and feedback are specified in §F in the full GDD, Part 2. A shot is a commitment: while scoped, the player's own pigeon moves at only 1.0 m/s and is conspicuous, and the shot's sound and feather puff reveal the shooter's approximate position to everyone watching.

**Step 6 — Scoring or penalty (immediate feedback).**
The server validates the hit (Master Plan §4.3 — server authority for competitive outcomes). The result is shown immediately and unambiguously:
- **Correct — human eliminated:** **+100 points** (PROPOSED — AWAITING USER APPROVAL), plus a streak bonus if this is a consecutive correct elimination (see §B.3). The eliminated human respawns after 5 seconds (see §B.4).
- **Wrong — NPC eliminated:** **−50 points** (PROPOSED — AWAITING USER APPROVAL). No streak bonus; the player's consecutive-correct streak resets to zero.
- **Miss:** no points, no penalty, but the 8-second cooldown still applies (PROPOSED — AWAITING USER APPROVAL) and the shot still reveals the shooter.

**Step 7 — Match progression.**
The match continues until a win condition is met (see §C.5). The HUD shows only the player's own score and the leader's score as a number with no name (see §J.4), so players know how far ahead or behind they are without knowing who leads. Full standings, with player names, are shown only on the results screen after the match ends — scores are attached to player names there, never to pigeons in the world. As the timer runs down, the pace changes naturally: leaders play safer (a −50 hurts more when you are ahead), trailers take riskier shots, and the flock reacts to eliminations and is replenished by replacement NPCs (see §G.8 in the full GDD, Part 2).

**Step 8 — Match ending.**
The match ends when a player reaches **300 points** or when the **5:00 match timer** expires (PROPOSED — AWAITING USER APPROVAL), whichever comes first. The end is announced with a short (2-second — PROPOSED — AWAITING USER APPROVAL) freeze-frame and a sound cue, then the results screen. There is no sudden-death overtime in the MVP (PROPOSED — AWAITING USER APPROVAL); a tie at the timer is broken by the tie-break rule in §C.5.

**Step 9 — Post-match results and replay.**
- **Results screen (MVP, PROPOSED — AWAITING USER APPROVAL):** final ranking (1st–8th), each player's score, correct eliminations, wrong eliminations, accuracy (correct ÷ total shots), best streak, and a "Match MVP" badge for the winner. Each player also sees their own personal bests: most correct in a match, best streak, and a short line naming their best moment (e.g. "3 correct in a row").
- **Match recap (MVP, PROPOSED — AWAITING USER APPROVAL):** a simple text/timeline recap — a list of the match's key events in order (e.g. "0:42 — You eliminated Player 3 (+100)", "1:15 — You eliminated an NPC (−50)"). No video, no 3D replay.
- **Full replay recording (post-MVP, PROPOSED — AWAITING USER APPROVAL):** recording and playing back a match from any camera is explicitly **not** in the MVP. It requires storing every player's position and state for 5 minutes, a replay UI, and significant storage/bandwidth. It is a post-MVP feature, to be reconsidered only after the online game is stable.

**Step 10 — Play again / menu.**
From results the player can tap **Play Again** (re-queue immediately into a new lobby) or **Menu**. There is no rematch with the same players in the MVP (PROPOSED — AWAITING USER APPROVAL); each match is a fresh lobby.

### B.3 Scoring inside the loop (canonical numbers)

All scoring numbers in this section are **PROPOSED — AWAITING USER APPROVAL**. They are repeated here so the loop can be read without flipping to another section; the authoritative scoring table is in §H in the full GDD, Part 2.

| Event | Points | Notes |
|---|---|---|
| Correct elimination (human) — 1st in a row | **+100** | PROPOSED — AWAITING USER APPROVAL |
| Correct elimination — 2nd consecutive | **+125** (+100 + 25 streak bonus) | PROPOSED — AWAITING USER APPROVAL |
| Correct elimination — 3rd consecutive | **+150** (+100 + 50 streak bonus) | PROPOSED — AWAITING USER APPROVAL |
| Correct elimination — 4th+ consecutive | **+100 + 25 × (streak − 1)** (4th = +175, 5th = +200, no cap in MVP) | PROPOSED — AWAITING USER APPROVAL |
| Wrong elimination (NPC) | **−50** | PROPOSED — AWAITING USER APPROVAL; streak resets to 0 |
| Miss (no hit) | 0 | PROPOSED — AWAITING USER APPROVAL; cooldown still applies |
| Being eliminated | 0 (no points lost) | PROPOSED — AWAITING USER APPROVAL; the opponent gains the points |
| Assist | No assist scoring in MVP | PROPOSED — AWAITING USER APPROVAL; assist +25 is post-MVP |

**Worked example (PROPOSED — AWAITING USER APPROVAL):** a player who eliminates a human (+100), then another human without a miss or wrong shot in between (+125), then an NPC (−50, streak reset), then a human (+100) ends that sequence at +275. A player who shoots four NPCs in a row is at −200 and has spent 32 seconds on cooldown — the design intent is that indiscriminate shooting loses matches.

### B.4 Respawn inside the loop

**Eliminated human respawns after 5 seconds at a random spawn point — PROPOSED — AWAITING USER APPROVAL.** Being eliminated costs the victim no points (PROPOSED — AWAITING USER APPROVAL); only the shooter gains. There is **no permanent elimination in the MVP** (PROPOSED — AWAITING USER APPROVAL) — every player stays in the match for the full 5 minutes, so a player who is eliminated early is not forced to watch the rest of the match. The 5-second respawn delay plus the 3-second spawn grace (see §C.4) means an eliminated player is out of action for 8 seconds total, which is long enough to feel like a punishment and short enough not to feel like a ban. Respawn is at a random spawn point (not the player's choice) so that a shooter cannot camp a known respawn.

### B.5 What the loop is NOT

- Not a game where you shoot first and ask later. The −50 penalty (PROPOSED — AWAITING USER APPROVAL) and the 8-second cooldown (PROPOSED — AWAITING USER APPROVAL) make that a losing strategy by design.
- Not a game where the best aimer always wins. A perfect aimer who cannot tell a human from an NPC will score −50 as often as +100. Identification is the primary skill; aiming is the execution of a decision already made.
- Not a game with a single dominant strategy. A player can win by hunting aggressively (many +100s, some −50s), by playing patiently (few shots, high accuracy, streak bonuses), or by blending so well that others waste shots on NPCs near them. The scoring is designed so that all three styles can reach 300 points (PROPOSED — AWAITING USER APPROVAL) in a 5-minute match (PROPOSED — AWAITING USER APPROVAL).

---

## C. Match structure

### C.1 Human player count — justification

**Minimum 4, recommended 6, maximum 8 human players — PROPOSED — AWAITING USER APPROVAL.**

| Count | NPC pigeons | Total birds on the roof | Why this number |
|---|---|---|---|
| **4 humans (minimum)** | **24 NPCs** | 28 | PROPOSED — AWAITING USER APPROVAL. The smallest match that still works. With 4 humans and 24 NPCs, each human is 1 in 7 birds — hard enough to hide, easy enough to find. Below 4, the game becomes a duel with a flock as decoration; there are too few human-vs-human interactions to create suspicion. |
| **6 humans (recommended)** | **30 NPCs** | 36 | PROPOSED — AWAITING USER APPROVAL. The intended default. 6 humans means 5 opponents to track — enough that you cannot watch everyone, few enough that you can remember who you suspect. 30 NPCs gives a 1-in-6 human-to-bird ratio (16.7% of birds are human, against 14.3% in the 4-player game), so identification is slightly easier than in the 4-player game — only the social complexity grows. |
| **8 humans (maximum)** | **36 NPCs** | 44 | PROPOSED — AWAITING USER APPROVAL. The largest match the MVP map and the iPhone can support. 8 humans means 7 opponents; the roof is crowded, shots are frequent, and the match is chaotic. Above 8, the map would need to be larger, the NPC count would need to rise to keep the ratio, and iPhone performance (draw calls, network state) would be at risk — see Phase 0 §1.1 (no GPU on the dev VM; iPhone performance is a Phase 10 concern). 8 is also the reference game's stated maximum, which is a useful sanity check, not a copied rule. |

**Why the NPC count scales with humans (24 / 30 / 36 — PROPOSED — AWAITING USER APPROVAL):** the hiding ratio stays close to 1 human in 6–7 birds but is **not** constant: 1 in 7 at 4 humans (14.3%), 1 in 6 at 6 humans (16.7%), 1 in 5.5 at 8 humans (18.2%). If NPCs stayed at 24 while humans rose from 4 to 8, humans would go from 1-in-7 birds to 1-in-4, and identification would become trivially easy. Scaling NPCs by 6 per 2 humans keeps the puzzle in the same band, so a match feels close to the same difficulty whether 4 or 8 humans join — slightly easier to solve in larger lobbies. The NPC counts are also a performance choice: 44 total birds is the MVP maximum the map and the target iPhones are designed around (see §I in the full GDD, Part 3).

**Two different numbers — do not confuse them (PROPOSED — AWAITING USER APPROVAL).** (A) Human share of the whole flock, including the shooter: 1 in 7 (14.29%) at 4 players, 1 in 6 (16.67%) at 6, 1 in 5.5 (18.18%) at 8 — this is the hiding ratio above. (B) Probability that a random shot hits another human: the shooter cannot target their own pigeon, so the targetable population is all birds minus the shooter — 3 other humans in 27 targetable birds (3/27 = 11.11%) at 4 players, 5 in 35 (5/35 = 14.29%) at 6, 7 in 43 (7/43 = 16.28%) at 8. At +100 correct / −50 wrong, the expected value of a random shot is −33.33 points at 4 players, −28.57 at 6, and −25.58 at 8 — random shooting loses points on average at every player count. The balance argument in §F.2.8 uses (B), never (A).

### C.2 Lobby and matchmaking

**Quick-play lobby, 30-second countdown — PROPOSED — AWAITING USER APPROVAL.**

- **Queue:** the player taps Quick Play and is placed in a queue. There is no skill-based matchmaking in the MVP (PROPOSED — AWAITING USER APPROVAL) — with a small early player base, strict skill matching would mean long waits for everyone. Players are matched first-come, first-served, up to 8.
- **Lobby countdown:** once the first player joins, a **30-second** lobby timer starts (PROPOSED — AWAITING USER APPROVAL). The lobby shows the current player count (e.g. "5/8 players"), the countdown, and a rotating tip. Players can leave the lobby freely before the match starts; leaving does not cost anything.
- **Match starts only with 4+ humans — PROPOSED — AWAITING USER APPROVAL.** If the 30-second timer expires with 4–8 humans, the match starts. If it expires with fewer than 4, the lobby **extends once** by a further 30 seconds (PROPOSED — AWAITING USER APPROVAL). If it still has fewer than 4 after the extension, the lobby **cancels** and players are returned to the menu with a "Not enough players — try again" message (PROPOSED — AWAITING USER APPROVAL).
- **No bot backfill in the MVP — PROPOSED — AWAITING USER APPROVAL.** A human slot is never filled by a bot pretending to be human. This is a deliberate integrity choice: if bots could be human players, a player could never be sure whether a "human" they eliminated was a real person, and the scoring would be meaningless. NPC pigeons are visibly NPCs in design terms (they are not scored as humans); a bot *disguised* as a human would blur that line. Bot backfill may be reconsidered post-MVP only if the player base is too small to fill lobbies, and only as an explicitly labelled practice mode — never as a silent substitute in ranked play.
- **No parties, no invites, no private lobbies in the MVP** (PROPOSED — AWAITING USER APPROVAL). These are post-MVP. The MVP is strangers, quick play, one map.

### C.3 Match duration

**30-second lobby + 15-second spawn/intro + 5:00 match timer — PROPOSED — AWAITING USER APPROVAL.**

| Phase | Duration | What happens |
|---|---|---|
| Lobby | **30s** | Players join, countdown runs, match starts at 4+ humans (see §C.2). PROPOSED — AWAITING USER APPROVAL |
| Spawn / intro | **15s** | Humans spawn into a live flock; movement and looking allowed; no elimination possible; match timer not running. PROPOSED — AWAITING USER APPROVAL |
| Match | **5:00** | The scored game. Timer counts down, visible in the HUD. PROPOSED — AWAITING USER APPROVAL |
| Results | No timer | Results screen until the player taps Play Again or Menu. PROPOSED — AWAITING USER APPROVAL |

**Why 5:00 (PROPOSED — AWAITING USER APPROVAL):** five minutes is long enough for the suspicion loop to develop (blend, observe, identify, shoot, respawn, adapt) and short enough for a phone session. A 300-point win (PROPOSED — AWAITING USER APPROVAL) is reachable in 5:00 by a good player (three correct eliminations in a row = 100 + 125 + 150 = 375), but not so easy that every match ends early. Shorter (3:00) would make the game feel rushed and make a single −50 (PROPOSED — AWAITING USER APPROVAL) disproportionately punishing; longer (8:00+) would make matches drag and drain battery. 5:00 is the middle that lets both patient and aggressive styles win.

### C.4 Spawn rules

**8 spawn points, random assignment, 3-second spawn grace — PROPOSED — AWAITING USER APPROVAL.**

- **Spawn points:** the MVP map has **8 spawn points** (PROPOSED — AWAITING USER APPROVAL) — one per human at the maximum lobby size — spread around the rooftops and street so that no two players spawn next to each other and no spawn point is in the open centre. Their exact positions are a map-design decision in §I (Part 3). Respawn reuses points at random, excluding the point the player just died at.
- **Random assignment:** at match start and on every respawn, the player is assigned a random spawn point, excluding the point they just died at (so a shooter cannot wait at the same point). The assignment is server-side (Master Plan §4.3).
- **3-second spawn grace (PROPOSED — AWAITING USER APPROVAL):** for 3 seconds after spawning (or respawning), the player **cannot be eliminated and cannot eliminate**. This is a two-way grace: it prevents spawn-killing (being shot the instant you appear) and prevents spawn-rushing (spawning and immediately shooting a bird next to you before anyone can react). During grace the player's pigeon is visually identical to every other pigeon — there is **no shield, glow, or icon** marking a graced player, because that would itself be a tell. The grace is invisible to other players; only the spawning player sees a small "Grace 3…2…1" indicator on their own HUD.
- **Spawn grace does not stack with respawn delay:** an eliminated player is out for 5 seconds (respawn delay, §B.4), then has 3 seconds of grace, then is fully in play.

### C.5 Start conditions, win conditions, tie-breaking

**Start conditions — PROPOSED — AWAITING USER APPROVAL:** the match starts when the lobby timer expires with 4–8 humans (§C.2). There is no "ready" button and no host; the server starts the match. If a player disconnects during the 15-second intro, the match still starts with the remaining players (minimum 4 must remain; if it drops below 4 during the intro, the match is cancelled and players return to the lobby — see §C.7).

**Win conditions — PROPOSED — AWAITING USER APPROVAL:** the match ends immediately when a player reaches **300 points** (first to 300 wins), **or** when the **5:00 timer** expires, in which case the highest score wins. Both are PROPOSED — AWAITING USER APPROVAL. The first-to-300 rule means a dominant player can end a match early; the timer means a close match always has a definite end.

**Tie-breaking — PROPOSED — AWAITING USER APPROVAL.** If two or more players are tied on points when the timer expires (or, in the edge case where two players reach 300 on the same server tick), the tie is broken in this order:
1. **Most correct eliminations** (the player who found the most humans wins).
2. **Fewest wrong eliminations** (if still tied, the player who shot the fewest NPCs wins).
3. **Earliest last correct elimination** (if still tied, the player whose most recent correct elimination happened earliest wins — i.e. the player who reached the tied score first).

If all three are still equal (extremely unlikely — it requires identical correct, wrong, and timing), the tied players share the win and both are shown as 1st.

**No sudden death, no overtime in the MVP** (PROPOSED — AWAITING USER APPROVAL). A tie-break is deterministic and immediate; the match does not extend.

### C.6 Lobby / matchmaking details not in the MVP

The following are **explicitly not in the MVP** (all PROPOSED — AWAITING USER APPROVAL) and are listed here so they are not accidentally built:
- Skill-based matchmaking / ranked ladders.
- Parties, friend invites, private lobbies, room codes.
- Map voting or map choice (one MVP map).
- Voice chat or text chat with strangers (see §D — communication is deliberately absent; suspicion is expressed by *action*, not discussion).
- Daily quests or battle passes (see §H in Part 2 — progression is post-MVP except for the results screen).

### C.7 Disconnect and reconnect behaviour

**30-second grace; dormant pigeon cannot be eliminated; removed after 30 seconds; no backfill — PROPOSED — AWAITING USER APPROVAL.**

- **Disconnect detected:** if a player's connection drops, their pigeon does not vanish instantly. It becomes **dormant**: it stands still (or continues its last idle animation), cannot move, cannot aim, and cannot be controlled.
- **Dormant pigeon scoring — PROPOSED — AWAITING USER APPROVAL:** a dormant pigeon **cannot be eliminated at all**. The server raycast ignores it entirely, so a shot aimed at one resolves exactly as a miss: the 8 s cooldown still applies, nothing is hit, no score event occurs, and **no message is shown** — not even "Player disconnected". A dormant pigeon is therefore indistinguishable from a resting NPC, and no feedback can reveal that the bird belongs to a disconnected human. (The old rule — dormant worth 0 points / 0 penalty with a "Player disconnected — no points" message — is deleted: that message itself told the shooter the bird was human.)
- **Reconnect grace:** the disconnected player has **30 seconds** to reconnect (PROPOSED — AWAITING USER APPROVAL). If they reconnect within 30 seconds, they resume control of the same pigeon, at the same position, with their score intact, and with a fresh 3-second spawn grace (§C.4). If they do not reconnect within 30 seconds, their pigeon is removed from the map and they are marked as "Left" on the results screen (their score stands, but they cannot win — a player who leaves cannot be ranked 1st, even if their score is highest at the timer).
- **No backfill in the MVP** (PROPOSED — AWAITING USER APPROVAL): a disconnected player's slot is not filled by a new player joining mid-match. Mid-match joins would break the suspicion loop (a new bird appearing mid-match is itself a giveaway). The match continues with fewer humans; NPC counts do not change (the NPC replacement rule, §G.8, keeps the NPC population at its starting count).
- **Match cancellation on mass disconnect:** if the human count drops below 4 *during the match* (not just the intro), the match continues — it is not cancelled. Cancelling a match in progress would punish the players who stayed. The minimum-4 rule (§C.2) applies to *starting* a match, not to finishing one.
- **Server / match host fails:** the match ends and all players return to the lobby with a "Match interrupted" message and no score recorded (PROPOSED — AWAITING USER APPROVAL). No partial scores are kept.


### C.8 Spectators

**No spectator mode in the MVP — PROPOSED — AWAITING USER APPROVAL.**

- **Eliminated players:** there is no spectator state for an eliminated player, because elimination is temporary — the player respawns after 5 seconds (§B.4). During those 5 seconds the player sees a **5-second death-cam** (PROPOSED — AWAITING USER APPROVAL): a short, fixed view from their pigeon's position showing the bird that eliminated them (or the direction the shot came from), showing only the direction the shot came from (for example, "shot came from the rooftops to your left"), with no shooter name. Names appear only on the post-match results screen. This gives the victim a hint about where the danger was without revealing who shot them, and without giving them a free roaming camera to scout the map while dead. After 5 seconds, the respawn happens automatically.
- **Spectator mode (watching a live match you are not playing in) is post-MVP** (PROPOSED — AWAITING USER APPROVAL). It raises moderation, cheating (a spectator could tell a friend where humans are), and streaming-delay problems that the MVP does not need. It may be reconsidered for tournaments or for a "watch a friend" feature, with a mandatory delay, after the core game is stable.
- **No "ghost" or free camera while dead:** the death-cam is fixed and short. A dead player cannot look around the map.

---

## D. Identification and deception mechanics

This is the most important design section in the GDD. If identification is too easy, the game is a shooting gallery. If it is too hard, the game is random. The whole design below is built to keep identification **skill-based, learnable, and never certain**.

### D.1 Design principles

1. **No labels — PROPOSED — AWAITING USER APPROVAL (see OD-21).** In the MVP there are **no name tags, no coloured outlines, and no icons over human pigeons** (PROPOSED — AWAITING USER APPROVAL). This is stated explicitly because it is the single most consequential identification decision: any label would make the game trivial. All pigeons — human and NPC — look identical at a glance. Differences are behavioural, not visual.
2. **Identification is probabilistic, not certain.** Every tell has a reliability (Low / Medium / High — see §D.6). No single tell proves a bird is human. A good player combines two or three tells before shooting; a great player also knows when a tell is a trap.
3. **Humans can deceive; NPCs can mislead.** Humans have tools to mimic NPCs (see §D.4). NPCs have deliberate variation that *sometimes* looks human (see §D.3). This two-way uncertainty is what makes the game a deduction game rather than a pattern-matching game.
4. **Observation takes time and exposes the observer.** Watching a bird means looking at it, which means not watching the birds behind you. Scoping (first-person, 2.5x, 0.6s scope-in — PROPOSED — AWAITING USER APPROVAL) narrows your vision to a circle and slows your own pigeon to 1.0 m/s (see §F.2.4). The best observers are also the most vulnerable.
5. **Skill is learnable.** A new player will shoot NPCs and lose points. After a few matches they will learn the tells in §D.6. After many matches they will learn the *meta*-tells: which tells good players fake, and which tells NPCs never fake. The game must be fun at all three stages.

### D.2 Movement patterns — how humans and NPCs move differently

**NPC movement (baseline):** NPC pigeons move in short, wandering bursts. They walk 2–4 steps, pause, turn their head, peck, walk again in a slightly different direction. Their paths are meandering and purposeless: they do not walk in straight lines toward a destination, they do not cross open ground directly, and they do not change direction sharply unless startled. Their speed is roughly constant within a narrow band, and they rarely stop dead for more than a few seconds unless perching or resting.

**Human movement (tendency):** humans move with *purpose*, even when they are trying not to. The tendencies that leak through — even for a careful player — are:
- **Straight lines:** a human walking to a vantage point, a flock, or a spawn point will take a straighter path than an NPC. NPCs wander; humans navigate.
- **Speed changes:** a human will walk, then stop, then walk faster — because they saw something, or because they are repositioning. NPC speed changes are gradual and tied to a behaviour state (foraging → walking → perching); human speed changes are sudden and tied to a *decision*.
- **Direction changes:** a human will turn 90° or 180° to look at a sound or a bird. NPCs turn their *heads* to look; they rarely turn their whole body sharply unless startled.
- **Edge behaviour:** humans gravitate to edges, cover, and high ground (rooftop lip, air-conditioning units, vents) because those are good shooting positions. NPCs distribute more evenly and do not seek vantage points.

**Design rule:** the game does not *force* humans to move differently — a disciplined human can mimic NPC wandering almost perfectly. The tells exist because *most* humans, *most* of the time, will not be perfectly disciplined, especially under time pressure in the last minute.

### D.3 Behavioural differences — what NPCs do that humans usually do not (and vice versa)

| Behaviour | NPC tendency | Human tendency |
|---|---|---|
| Pecking / foraging | Frequent, rhythmic, in bouts of 3–8 pecks at the same spot. The head bobs down and up in a regular pattern. | Infrequent or irregular. A human pecking is *performing* pecking — the rhythm is often too even, too long, or stops the instant another bird gets close. |
| Head-turning / looking | Constant, small, side-to-side head turns while walking or standing. The bird looks around without moving its body. | Less frequent head-turning, or head-turning that *tracks* a specific bird (the head follows a target). A human's gaze has a target; an NPC's gaze wanders. |
| Perching / resting | Perches on ledges, wires, and AC units for 8–20 seconds, often in groups. Takes off and lands in a predictable arc. | Perches alone, or perches in a spot with a sightline to a flock rather than with the flock. Lands and immediately looks around, rather than settling. |
| Startle response | When a shot is fired nearby, nearby NPCs flutter a short distance (1–3 m) and then resume foraging within a few seconds. The response is local and brief. | When a shot is fired, a human will either freeze (hoping not to be noticed) or move decisively (repositioning). Freezing for too long is suspicious; moving decisively is suspicious. Both are tells. |
| Social spacing | NPCs maintain a loose, comfortable distance from each other (0.5–1.5 m) and drift together as a flock. They do not follow a single bird. | Humans will drift *toward* a bird they suspect, closing the distance to get a better look or a closer shot. Following one bird through the flock is a strong tell. |
| Reaction to a dead bird | NPCs near an elimination flutter briefly, then avoid the spot for a short time. They do not gather around it. | Humans will often look toward the feather puff, or move toward it to see who was eliminated. Looking at the puff is natural — but it is also a tell. |

### D.4 Environmental interactions and deception tools

**What the environment offers (MVP map — see §I, Part 3):**
- **Seed piles / foraging spots:** scattered patches where NPCs prefer to peck. A human pecking at a seed pile blends in; a human pecking on bare concrete does not. The map is designed so that foraging spots are also sightlines — you can watch the flock *while* you pretend to eat.
- **Perches:** ledges, AC units, vents, and wires. Perching is a legitimate NPC behaviour, so a human on a perch is not automatically suspicious — but a human on a *high* perch with a clear view of the whole roof is in a shooting position, and other players know it.
- **Cover:** AC units, vents, and low walls break line of sight. A bird behind cover cannot be shot, but it also cannot see. Moving between cover in a straight line is a tell (§D.2).
- **Flock drift:** NPC flocks slowly drift across the roof over the course of a match (following seed piles and shade). A human who does not drift with the flock is left alone in an empty part of the roof — conspicuous. A human who drifts *with* the flock is hidden, but must keep moving to stay hidden.

**How humans deceive (tools available to every human, no unlock required):**
- **Mimic pecking:** the player can peck (an interaction available to humans — see §E, Part 2) in the same rhythm as NPCs. This is the primary deception tool. It costs nothing, but it costs *time* — while you are pecking you are not moving to a better position.
- **Flock shadowing:** the player can walk inside a flock, matching its speed and direction, so that they are one bird among many. This is effective but risky: if the flock moves away from a good shooting position, the player must choose between staying hidden and getting a shot.
- **Stillness:** the player can stand perfectly still, like a resting NPC. This is effective for a few seconds; beyond ~10 seconds it becomes suspicious, because NPCs rarely stand perfectly still for that long without a head-turn or a peck.
- **No dedicated "deception button":** there is no disguise power, no "act like NPC" mode, and no cooldown-based deception ability in the MVP. Deception is *behavioural* — it is what the player does with the normal movement and pecking controls. This is deliberate: a button would make deception a resource to manage, rather than a skill to learn.

### D.5 Observation tools

Humans have two observation tools in the MVP. Neither reveals a human directly.

**1. The scope (APPROVED — first-person/scope aiming; numbers PROPOSED — AWAITING USER APPROVAL).**
- Raising the scope switches to first-person view at **2.5x zoom** with a **0.6-second scope-in** (PROPOSED — AWAITING USER APPROVAL).
- The scope is for *confirmation*, not *searching*: it narrows vision to a circle, so it is bad for scanning the whole roof and good for examining one bird closely. A player who scopes a bird can see its head-turns, pecking rhythm, and micro-movements more clearly — the tells in §D.6 become easier to read at 2.5x.
- While scoped, the player's pigeon moves at only 1.0 m/s and the scope's glint/sound is audible/visible to nearby players (a soft click on scope-in). Scoping is itself a tell: a bird that suddenly stops and stares is a bird that is aiming.
- Scope use is unlimited. The Seedshot can be fired hipfire (8° spread) or scoped (1.5° spread) — see §F for the complete rule.

**2. Listen — hold-to-hear coo proximity cue (PROPOSED — AWAITING USER APPROVAL).**
- **What it is:** the player holds the **LISTEN** button (touch and hold — left edge above the joystick, see §J.4/§J.5; online version only — §N.2 row 24, no LISTEN button in the prototype HUD). While held, the game amplifies nearby pigeon coos through spatial audio, and shows a faint, direction-only indicator (a soft pulsing arc at the screen edge pointing toward the *nearest* cooing bird — not naming it, not marking it in the world). Cooing birds are NPCs — humans never coo (§K.3) — so Listen locates the flock and checks behind cover; it does not identify humans. The arc is the one exception to §J.4's "no off-screen indicators" rule.
- **What it tells you:** only that *a* bird is cooing nearby, and roughly which direction. It does not say whether the bird is human or NPC, and it does not mark the bird. Its value is that human players coo differently — see Tell #8 in §D.6.
- **Limits (PROPOSED — AWAITING USER APPROVAL):** Listen can be held for a maximum of **3 seconds**, then has a **5-second cooldown**, shown as a radial sweep around the LISTEN button (§J.4). Listen works on the ground or perched only — not while scoped, flying, gliding, or in spawn grace. While listening, the player cannot move (the pigeon stands still, head tilted — itself a visible behaviour). The indicator is direction-only, with no distance number. These limits exist so Listen is a *check* ("is there a bird behind that AC unit?") rather than a permanent radar.
- **Why a limit matters:** without a limit, Listen would become a wall-hack — hold it forever and always know where birds are. With a 3-second hold and a 5-second cooldown, it is a tool for confirming a suspicion, not for finding one.

**What is NOT an observation tool in the MVP:** there is no "detect" pulse, no thermal vision, no footprint trail, and no sound radar that marks humans. All such tools are post-MVP, if ever — they would undermine the core skill of watching behaviour.

### D.6 Tells table — how to spot a human (and how reliable each tell is)

Reliability is the probability that a bird showing this tell is human, *given that you have observed it clearly*. "High" does not mean "certain" — it means "worth a shot if you have a second tell as well". Every tell can be faked by a good human or mimicked by chance by an NPC. That is the point.

| # | Tell | Human tendency | NPC tendency | Reliability |
|---|---|---|---|---|
| 1 | **Straight-line walking** | Walks in a straight line toward a destination (vantage point, flock, cover). Path is direct, with few detours. | Wanders in meandering curves; changes direction every few steps without a destination. | **Medium** |
| 2 | **Sudden speed change** | Walks, then suddenly stops or suddenly hurries — a decision made visible. Often happens right after a shot or a sound. | Speed changes are gradual and tied to a behaviour state (foraging → walking). No sudden hurries. | **Medium** |
| 3 | **Whole-body turn to track** | Turns the whole body 90°+ to face a bird or a sound, and holds that facing. | Turns the head to look; the body stays facing its direction of travel. Whole-body turns are rare and brief. | **High** |
| 4 | **Pecking rhythm is wrong** | Pecks in a too-even rhythm, or pecks for too long at one spot, or stops pecking instantly when another bird approaches. Performing, not foraging. | Pecks in bouts of 3–8, with natural pauses and head-turns between bouts. Rhythm varies. | **Medium** |
| 5 | **Following one bird** | Drifts toward a single bird, closing distance, matching its movements. The human is hunting that bird. | Does not follow a single bird. Drifts with the flock as a whole, maintaining loose spacing. | **High** |
| 6 | **Perching for the view, not the rest** | Perches alone on a high spot with a clear sightline to the flock, and looks around immediately on landing rather than settling. | Perches in groups, on any perch, and settles (head tucked, occasional preen) for 8–20 seconds. | **Medium** |
| 7 | **Freezing after a shot** | Freezes completely for several seconds after a nearby shot, hoping not to be noticed. No head-turn, no peck — total stillness. | Flutters a short distance (1–3 m) after a shot, then resumes foraging within a few seconds. Does not freeze. | **High** |
| 8 | **Coo timing (Listen cue)** | Never coos — there is no Coo control and humans do not coo in the MVP (see §K.3). A silent bird may be a human or a quiet NPC. | Coos frequently and randomly, as part of foraging and flocking. Cooing is background noise for NPCs. | **Low** — a cooing bird is certainly an NPC, but coos are so frequent that the tell identifies the flock, not the humans in it. |
| 9 | **Ignoring seed piles** | Walks past a seed pile without pecking, or pecks once and moves on — the human is not hungry, they are hunting. | Stops at seed piles and forages. A seed pile is the most attractive thing on the roof to an NPC. | **Low** |
| 10 | **Cover-to-cover sprint** | Moves between cover in a direct line, quickly, then stops behind the next cover. The movement is purposeful and exposed. | Does not use cover tactically. Walks in the open, or stays near cover without moving between pieces of cover. | **Medium** |

**How to use the table (implementation guidance):**
- **One Low tell = ignore it.** A single Low tell is noise. Shooting on a Low tell alone is how you score −50 (PROPOSED — AWAITING USER APPROVAL).
- **One Medium tell = watch longer.** Keep the bird in view for 5–10 seconds (PROPOSED — AWAITING USER APPROVAL). If a second tell appears, consider scoping.
- **One High tell = scope it.** A High tell is worth a closer look through the 2.5x scope (PROPOSED — AWAITING USER APPROVAL). If the scope confirms a second tell, shoot.
- **Two tells of any reliability = shootable.** Two independent tells (e.g. straight-line walking + following one bird) are, in playtesting terms, the intended "shoot" threshold. The GDD does not guarantee a hit is correct — it guarantees that a player who waits for two tells will be right far more often than a player who shoots on one.
- **NPC "suspicious" variation:** to prevent the table from becoming a checklist that always works, NPCs are designed (see §G, Part 2) to *sometimes* show a Low or Medium tell by chance — an NPC will occasionally walk in a straight line, or perch alone, or ignore a seed pile. The rate is tuned so that a single tell is never proof. The exact variation rate is a Phase 5 tuning parameter, not a GDD number.

### D.7 False signals and deception — the other side of the table

**Humans deceiving (what a good human does):**
- A good human will *deliberately* show NPC behaviours: peck in bouts, wander in curves, perch in a group. (Humans cannot coo — see §D.6 Tell #8 — so cooing is not a behaviour a human can perform.) This is not a power — it is the player choosing to play slowly and patiently.
- A good human will *fake* a tell to bait a shot: walk in a straight line toward a flock, then stop and peck — inviting an opponent to shoot the "obvious" human, who is actually an NPC the human walked next to. Baiting is a legitimate, skillful play.
- A good human will use the death of another player: when a feather puff appears, most players look at it. A good human looks *away* — or looks at it *like an NPC would* (a brief head-turn, then back to pecking).

**NPCs misleading (what the game does to protect humans):**
- NPCs have deliberate behavioural variation (see §D.6, last bullet): a small percentage of NPCs will, by design, show a Low or Medium tell. This is not a bug — it is the game's way of ensuring that no tell is ever certain.
- After an elimination, nearby NPCs flutter and scatter. For a few seconds the flock is chaotic, and *every* bird looks suspicious. This is the game's natural "smoke screen" after a shot, and it protects the shooter from immediate retaliation.

**What the game will NOT do:**
- The game will not spawn an NPC that is *identical* to a human in every way and then mark it as human. There is no "decoy human" NPC.
- The game will not punish a player for being good at deception. If a human mimics NPCs perfectly for a whole match, they deserve to win — the counterplay is that perfect mimicry means they are not shooting, and not shooting means not scoring.

### D.8 Skill-based identification — progression of skill

| Skill level | What the player does | Typical result |
|---|---|---|
| **Beginner (matches 1–3)** | Shoots the first bird that looks odd. Scopes constantly. Chases birds. | Many −50s (PROPOSED — AWAITING USER APPROVAL). Learns that shooting everything loses. |
| **Intermediate (matches 4–15)** | Waits for one Medium/High tell. Uses Listen to check behind cover. Pecks to blend in. | Roughly even correct/wrong. Learns the tells table. |
| **Advanced (matches 16+)** | Waits for two tells. Fakes tells to bait shots. Uses the flock as cover. Knows when *not* to shoot (a leader protecting a lead). | Positive score, streak bonuses (+125, +150 — PROPOSED — AWAITING USER APPROVAL). Wins by patience. |
| **Expert** | Reads the *meta*: knows which tells opponents fake, baits shots, and uses the death-cam information (who shot them, from where) to hunt the shooter after respawn. | Wins consistently, but never by a large margin — the game is designed so that even an expert can be fooled by a disciplined beginner who simply pecks and wanders. |

**Design intent:** the skill curve is about *judgement*, not *reflexes*. A player with slow reactions but good judgement will beat a player with fast reactions but poor judgement. That is the correct skill for a social-deduction game, and it is why the Seedshot has an 8-second cooldown (PROPOSED — AWAITING USER APPROVAL) rather than a fast fire rate — the game wants you to think before you shoot.

### D.9 What is explicitly NOT in the MVP (identification)

- **No name tags, no coloured outlines, no icons over human pigeons in the MVP** (PROPOSED — AWAITING USER APPROVAL). Repeated here because it is the most important negative rule in this section: if any of these appear, the game is broken.
- No "suspicion meter" over a bird, no heat map, no "this bird is 70% human" indicator.
- No voting, no discussion phase, no accusation system. Suspicion is resolved by shooting, not by talking.
- No death-cam replay of the victim's perspective (the 5-second death-cam in §C.8 shows the *shooter's* direction, not a full replay).

---

## Cross-references and dependencies

| This section | Depends on / feeds into |
|---|---|
| §A (identity) | Master Plan §2–§3 (approved concept); Phase 0 §2 (reference video — broad inspiration only, no copied assets/UI/branding) |
| §B (loop) | §C (match structure), §F (aiming/elimination, Part 2), §H (scoring, Part 2) |
| §C (match structure) | §B (loop), §G (NPC AI, Part 2 — NPC counts 24/30/36), §I (map — 8 spawn points, Part 3) |
| §D (identification) | §E (movement, Part 2 — what "mimic pecking" means in controls), §F (scope, Part 2), §G (NPC AI — suspicious variation, Part 2), §J (HUD — no labels, Part 3) |

## Open decisions in this part (mapping to GDD-Open-Decisions.md: title → OD-01; age → OD-13; player/NPC counts → OD-02/OD-03; lobby/match → OD-04/OD-07/OD-10; scoring → OD-05/OD-06/OD-07; Seedshot → OD-08; respawn → OD-09; bot backfill/spectator/Listen → OD-10/OD-11/OD-12; no-labels rule → OD-21) (for GDD-Open-Decisions.md)

1. Working title: approve "Coovert Ops" or pick an alternative (see §A.1).
2. Target age: approve 13+ or choose a different rating target (see §A.3).
3. Human player count 4 / 6 / 8 and NPC counts 24 / 30 / 36 — PROPOSED — AWAITING USER APPROVAL (see §C.1).
4. Lobby 30s, intro 15s, match 5:00, first to 300 — PROPOSED — AWAITING USER APPROVAL (see §C.2–C.5).
5. Scoring +100 / −50, streak +25 per consecutive correct, no assist in MVP — PROPOSED — AWAITING USER APPROVAL (see §B.3).
6. Seedshot: 8s cooldown, 30m range, 2.5x scope, 0.6s scope-in, no ammo limit — PROPOSED — AWAITING USER APPROVAL (see §B.2, Step 5).
7. Respawn 5s, spawn grace 3s, no permanent elimination — PROPOSED — AWAITING USER APPROVAL (see §B.4, §C.4).
8. No bot backfill, no spectator mode in MVP, Listen 3s hold / 5s cooldown — PROPOSED — AWAITING USER APPROVAL (see §C.2, §C.8, §D.5).
9. No name tags / outlines / icons over human pigeons in MVP — PROPOSED — AWAITING USER APPROVAL (see §D.1, §D.9).

## What this draft does NOT decide

- Engine, backend, server architecture, hosting provider (Phase 2).
- Exact map layout, spawn point positions, art direction (Parts 2–3 and Phase 2/7).
- Final App Store age rating (Phase 11).
- Monetisation (Part 2, §M — proposal only, not in the MVP unless the user approves a reason).

---
*End of GDD Part 1 (Sections A–D). Sections E–H are in Part 2; Sections I–O are in Part 3. Canonical numbers in this part are exactly as given in the task brief; every one is labelled PROPOSED — AWAITING USER APPROVAL.*

---

## E. Movement and pigeon behaviour

### E.1 Design intent

Movement must serve the identification game, not fight it. A human pigeon must be able to *look* like an NPC pigeon — walking, pecking, perching — and must also be able to break cover quickly: sprint, take off, reposition, and aim. That tension is the game. So movement is deliberately pigeon-scaled and readable at a glance: ground movement is slow and waddling, flight is fast but short, and every change of mode (ground → air, air → perch) is visible to an observer for at least a fraction of a second.

All speeds, times, and rates in this section are proposals.

### E.2 Ground movement

| Rule | Value | Status |
|---|---|---|
| Walk speed | 2.2 m/s | **PROPOSED — AWAITING USER APPROVAL** |
| Scurry speed | 3.8 m/s at full joystick deflection | **PROPOSED — AWAITING USER APPROVAL** |
| Acceleration: time to full speed from standstill | 0.4 s (ground and air) | **PROPOSED — AWAITING USER APPROVAL** |
| Deceleration: time to stop from full speed | 0.4 s (ground); 0.6 s in air (glide-out) | **PROPOSED — AWAITING USER APPROVAL** |
| Turn rate, ground | 180°/s | **PROPOSED — AWAITING USER APPROVAL** |
| Turn rate, air | 120°/s | **PROPOSED — AWAITING USER APPROVAL** |

**Walk (2.2 m/s)** — **PROPOSED — AWAITING USER APPROVAL** — is the default, blending speed. It matches the NPC wander speed band (see §G.4), so a walking human does not stand out by speed alone. Walking is the speed at which pecking, drinking, and close observation are possible.

**Scurry (3.8 m/s, full joystick deflection)** — **PROPOSED — AWAITING USER APPROVAL** — is the tell. Pushing the joystick to full deflection makes the pigeon visibly hurry: faster leg cycle, body lower, head forward. It is the fastest ground movement, but it is *loud* as a signal — any observer who sees a pigeon scurry has a reason to watch it. Scurrying has no stamina cost on the ground (stamina is a flight resource only, §E.3), so the cost of scurrying is exposure, not exhaustion. The player cannot peck, drink, or perch while scurrying; releasing the joystick toward neutral returns to walk after the 0.4 s deceleration.

**Turning and acceleration.** Turn rate is 180°/s on the ground and 120°/s in the air — **PROPOSED — AWAITING USER APPROVAL** in both cases. The slower air turn rate is deliberate: a flying pigeon cannot snap-turn, so flight commits the player to a direction and makes flight itself a readable signal. Acceleration to full speed takes 0.4 s — **PROPOSED — AWAITING USER APPROVAL** — in both modes, so movement starts feel responsive on touch input without being instantaneous; there is no "teleport" start that would look inhuman. While scoped (see §F.2), ground movement is capped at 1.0 m/s regardless of walk/run input.

**Direction of movement vs. facing.** The pigeon always faces its direction of travel on the ground (no strafing). The camera is third-person behind the pigeon (APPROVED, A.2); the left virtual stick steers, and the pigeon turns toward the stick direction at the turn rate above. Looking around while perched (§E.5) is the only ground state where facing and movement decouple.

### E.3 Flight — takeoff, flight, glide, landing

| Rule | Value | Status |
|---|---|---|
| Flight speed | 7 m/s | **PROPOSED — AWAITING USER APPROVAL** |
| Flight stamina | 6 s of powered flight | **PROPOSED — AWAITING USER APPROVAL** |
| Stamina recharge | 4 s on ground or perch (full recharge) | **PROPOSED — AWAITING USER APPROVAL** |
| Takeoff from ground | Needs 1 s run-up (walk or scurry), then press the Fly button | **PROPOSED — AWAITING USER APPROVAL** |
| Takeoff from perch | Instant (press Fly from perch, no run-up) | **PROPOSED — AWAITING USER APPROVAL** |
| Glide | Entered by releasing the Fly button, or automatically when stamina empties — unpowered, descending, steerable glide | **PROPOSED — AWAITING USER APPROVAL** |
| Landing | Automatic on approach to a landable surface (within landing range and below a shallow descent angle), plus a landing animation state; 0.5 s recovery, cannot shoot | **PROPOSED — AWAITING USER APPROVAL** |

**Takeoff from the ground** needs a 1 s run-up — **PROPOSED — AWAITING USER APPROVAL**. The player moves (scurry or walk) for 1 s, then taps the Fly button; the pigeon enters the takeoff animation (wings spread, two hops) and becomes airborne. Tapping the Fly button without the run-up does nothing (with a small "not ready" feedback pulse on the button, so the player learns the rule rather than wondering). Once airborne, holding the Fly button keeps the pigeon flapping and releasing it enters glide — see the state machine below. A Fly press that began before the 1 s run-up was complete does not trigger takeoff; the player must press again after the run-up. The 1 s run-up is itself a signal: a pigeon visibly hurrying and then launching is the most human-looking thing in the game, and a good observer will notice it.

**Takeoff from a perch** is instant — **PROPOSED — AWAITING USER APPROVAL**. A perched pigeon presses the Fly button and is immediately airborne, with no run-up. There is no Jump control — the Fly button is the only takeoff control. This makes perches valuable as escape and repositioning points, and it rewards the player who planned a perch in advance.

**Powered flight (7 m/s, 6 s stamina)** — **PROPOSED — AWAITING USER APPROVAL**. In flight the pigeon moves at 7 m/s in the direction it faces, steered by the same stick at the 120°/s air turn rate. Powered flight consumes stamina: 6 s of continuous powered flight, shown as a small wing/stamina bar under the crosshair area (exact HUD layout is Section J). When stamina empties, powered flight ends — the pigeon does not fall out of the sky; it transitions to glide automatically (below), whatever the Fly button is doing. Releasing the Fly button at any time while airborne also enters glide, and pressing it again while gliding resumes powered flight if stamina remains.

**Stamina recharge (4 s on ground or perch)** — **PROPOSED — AWAITING USER APPROVAL**. Stamina recharges fully after 4 s spent on the ground or on a perch. Recharge does not happen in the air. The recharge timer restarts if the pigeon takes off again before it completes — there is no partial-credit banking in the MVP, so the rule is simple to learn: land, wait 4 s, fly again. The HUD stamina bar refills over those 4 s so the player can time the next flight.

**Glide (release the Fly button, or stamina empty)** — **PROPOSED — AWAITING USER APPROVAL**. Releasing the Fly button while airborne puts the pigeon into an unpowered glide: wings held out, speed decays from 7 m/s toward ~4 m/s, altitude falls gently, and the joystick still steers. Glide costs no stamina and does not recharge it. Glide also begins automatically the moment stamina empties, even while the player is still holding the Fly button — holding with empty stamina has no effect, and the pigeon stays in glide until it lands or resumes powered flight (which needs stamina). Pressing the Fly button again while gliding resumes powered flight if stamina remains. Glide ends only by landing (automatic, below) or by resuming powered flight. Glide exists so a flight is not a hard 6 s cliff — a player can cross a rooftop gap on a glide, and an observer sees a gliding pigeon as a distinct, readable shape.

**Flight state machine — one canonical sequence (PROPOSED — AWAITING USER APPROVAL, whole table).** Every flight description in this document (§J.5, §N.2 row 3, MVP-Scope row 3, §I.8) follows this table; if any of them disagrees with it, this table governs.

| # | From | Input / event | To | Notes |
|---|---|---|---|---|
| 1 | Grounded | 1 s run-up, then press Fly (press begun after the run-up is satisfied) | Takeoff → Powered flight | Press without run-up: nothing + "not ready" pulse. A press begun before the run-up completed does not auto-fire |
| 2 | Perched | Press Fly | Takeoff → Powered flight | Instant, no run-up. No Jump control |
| 3 | Powered flight | Hold Fly | Powered flight | Stamina drains (6 s total) |
| 4 | Powered flight | Release Fly | Glide | Unpowered, steerable, speed 7 → ~4 m/s |
| 5 | Glide | Press Fly (stamina remaining) | Powered flight | Flapping resumes |
| 6 | Glide | Hold Fly (stamina empty) | Glide (no change) | Holding with empty stamina has no effect |
| 7 | Powered flight | Stamina empties | Glide (automatic) | Happens whatever the button is doing |
| 8 | Powered flight / Glide | Reach a landable surface (within landing range, below a shallow descent angle) | Landing → Grounded / Perched | Automatic. 0.5 s recovery, cannot shoot |
| 9 | Grounded / Perched | 4 s continuous on ground or perch | Stamina fully recharged | No partial credit; the timer restarts on an early takeoff |
| 10 | Anywhere airborne | Leave the map boundary | Auto-glide (recovery) → Landing | Separate state: automatic, non-steerable, max 3 s, no shooting (§I.8) |
| 11 | Scoped (ground / perch) | Press Fly | Nothing | No takeoff while scoped (§F.2.4) |

No shooting while airborne, gliding, or auto-gliding. The Fly button has one meaning per state — it never means two different things in the same state.

**Landing (automatic on approach, plus a landing animation state)** — **PROPOSED — AWAITING USER APPROVAL**. The player does not need to press a Land button. When a flying/gliding pigeon approaches a landable surface (rooftop, street, ledge, perch) within landing range and below a shallow descent angle, the game lands it automatically: the pigeon flares, feet come down, and the landing animation state plays (see §E.7). Landing is followed by a 0.5 s recovery (see §J.5) during which the pigeon cannot shoot. If the approach is too steep or too fast, the pigeon bounces/slides a short distance and then lands — never a hard crash, never damage in the MVP. Landing on a non-landable surface (a wall face, a chimney side) is not possible; the pigeon slides along it (§E.4) and keeps flying or glides down.

**Flight limits in the MVP.** Flight altitude is capped by the map boundary (see Section I in the full GDD): the pigeon cannot fly above the rooftop skyline height that the map defines. There is no ceiling HUD element in the MVP; the pigeon simply levels off at the cap. Flying out of the map horizontally is prevented by the same boundary. These caps keep the readable play space small and keep flight a repositioning tool, not an escape from the match.

### E.4 Collision and navigation

| Rule | Value | Status |
|---|---|---|
| Collision shape | Capsule, pigeon-sized (tuned in Phase 3 greybox) | **PROPOSED — AWAITING USER APPROVAL** |
| Wall behaviour | Slide along walls; no clipping through solid geometry | **PROPOSED — AWAITING USER APPROVAL** |
| Perch behaviour | No clipping through perches; a pigeon lands *on* a perch, never inside it | **PROPOSED — AWAITING USER APPROVAL** |
| Pigeon–pigeon collision | Soft push (pigeons do not pass through each other; they nudge apart) | **PROPOSED — AWAITING USER APPROVAL** |
| Falling | No fall damage in MVP | **PROPOSED — AWAITING USER APPROVAL** |

**Capsule collision** — **PROPOSED — AWAITING USER APPROVAL** — is the MVP collision model: a single vertical capsule approximating the pigeon body, used for walls, ledges, AC units, and other solid geometry. It is deliberately simple so the greybox (Phase 3) can prove movement before art exists. Exact capsule radius/height are tuning values for Phase 3, not design decisions for this draft.

**Slide along walls; no clipping** — **PROPOSED — AWAITING USER APPROVAL**. When a walking, scurrying, or flying pigeon meets a wall, it slides along the wall's face in the direction of the remaining movement component. It never passes through the wall, never gets stuck on a corner in the MVP (corners are rounded in the greybox collision, or the slide resolves around them), and never clips through a perch: a pigeon that lands on a perch stands on top of it, and a pigeon that flies into the side of a perch slides down or around it.

**Pigeon–pigeon collision (soft push)** — **PROPOSED — AWAITING USER APPROVAL**. Human and NPC pigeons do not pass through each other. When two pigeons overlap, they are gently pushed apart to their capsule radii. The push is soft — it does not knock a pigeon off a perch or interrupt a peck — so a player can still mingle inside a flock without being shoved out of it. This also prevents the most obvious "ghost" tell: a human passing through an NPC would be instantly recognisable.

**No fall damage in MVP** — **PROPOSED — AWAITING USER APPROVAL**. Falling from a rooftop to the street costs time, not health. There is no health system in the MVP at all; the only way to be removed from play is elimination by another player (see §F).

**Navigation (design level).** Human navigation is player-driven (stick + takeoff/glide). NPC navigation is AI-driven (see §G). There is no auto-pathing for humans in the MVP and no waypoint system. The map is small enough (Section I) that the player can learn it in one match.

### E.5 Perching and resting

| Rule | Value | Status |
|---|---|---|
| Perch points | Ledges, AC units, wires (map-defined perch points; see Section I) | **PROPOSED — AWAITING USER APPROVAL** |
| Perched state | Stationary; can look around (camera orbits, pigeon does not move) | **PROPOSED — AWAITING USER APPROVAL** |
| Takeoff from perch | Instant (no run-up) | **PROPOSED — AWAITING USER APPROVAL** |
| Entering a perch | Land on it (automatic landing, §E.3) or walk onto a low ledge | **PROPOSED — AWAITING USER APPROVAL** |
| Leaving a perch | Takeoff, or hop down (walk off the edge → short drop → land) | **PROPOSED — AWAITING USER APPROVAL** |
| Resting (ground) | Rest is a flavour state only in MVP — no stamina or score effect beyond the 4 s flight-stamina recharge | **PROPOSED — AWAITING USER APPROVAL** |

**Perch points** — **PROPOSED — AWAITING USER APPROVAL** — are map-defined: ledges, air-conditioning units, and wires. A perch point is a small, flat, landable surface that the map marks as a perch (not every ledge is a perch; only marked ones count, so the player can learn them). Wires are the narrowest perch: a pigeon on a wire is silhouetted and very visible, which is the trade-off for the vantage point.

**Perched behaviour.** A perched pigeon is stationary — it does not walk, scurry, or peck while perched. It *can* look around: the camera orbits freely while the pigeon stays put, so a perched player can scan the flock and the rooftops. This is the observation post of the game, and it is also a risk: a stationary pigeon on a wire is easy to aim at (§F.7). A perched pigeon can aim and fire (§F) — scoping from a perch is allowed, with the same movement and glint rules as scoping on the ground.

**Resting.** Resting on the ground is a flavour state in the MVP — the pigeon sits, wings folded — with no score or stamina effect beyond the 4 s flight-stamina recharge that already happens on the ground (§E.3). Rest is **automatic, with no button**: after 3 s with no movement input (PROPOSED — AWAITING USER APPROVAL), the pigeon sits; any movement input exits Rest immediately. The idle animation plays after >1 s with no input (§E.7), and Rest follows at 3 s if the player still does not move. Resting is included so a human can *look* resting, exactly as NPCs do (§G.3). It is not a separate mechanic, heal, or buff.

### E.6 Environmental interaction

| Interaction | Behaviour | Status |
|---|---|---|
| Pecking seeds | Player can peck at a seed pile: head-bob animation, small seed-particle puff, no score effect | **PROPOSED — AWAITING USER APPROVAL** |
| Drinking | Player can drink at a water point: within 1.5m of a water point (see §I.1 — Roof A tank drip, street puddle, Roof B ledge drip) a context DRINK button appears (§J.5); tapping it plays a 2s head-dip (PROPOSED — AWAITING USER APPROVAL), no score effect | **PROPOSED — AWAITING USER APPROVAL** |
| Scattering when startled | A pigeon (human or NPC) that is startled — by a sprint within 2 m or a shot within 15 m — scatters: short hop + wing-flutter away from the cause (see §G.5 for NPCs) | **PROPOSED — AWAITING USER APPROVAL** |
| Seed piles / flock centres | Seed piles are map-placed attractors; NPCs drift toward them (§G.4). Humans may peck there to blend in | **PROPOSED — AWAITING USER APPROVAL** |

**Why interaction matters.** Pecking and drinking are not scoring mechanics — they are *disguise* mechanics. A human who never pecks, never drinks, and never rests looks different from the flock over a 5:00 match — **PROPOSED — AWAITING USER APPROVAL** for the match duration — and a good observer will notice. A human who pecks at the same seed pile as five NPCs is much harder to pick out. The interactions are therefore deliberately free, quick, and available everywhere there is a seed pile or water point. They cost nothing but time, and time is the resource the match timer pressures.

**Scattering.** Scattering is a shared reaction, not a human-only tell: both humans and NPCs scatter when startled (a sprint within 2 m, or a shot fired within 15 m — **PROPOSED — AWAITING USER APPROVAL** for both distances; see also §G.5). For a human, scattering is automatic and brief — a hop and flutter away from the cause, after which the player regains control. The player cannot suppress a scatter; that is the point. A flock that scatters together hides the human inside it.

### E.7 Animation states required for MVP

16 animation states are required for the MVP. They are split into two sets so Phase 3 does not have to deliver production animation: **Phase 3 placeholder subset (states 1–12)** — greybox placeholder poses/clips sufficient to read the state, used in the Phase 3 greybox prototype; **Phase 4 production set (states 13–16: Drink, Scatter, Scope/Aim, Rest)** — finished clips, replacing the Phase 3 placeholders (a head-dip, a hop, a head-up pose, a sit) in Phase 4. Every state listed is **Essential (MVP)** unless marked otherwise. Exact clip lengths and blend times are Phase 4 tuning, not design decisions.

| # | Animation state | When it plays | MVP / Future |
|---|---|---|---|
| 1 | Idle | Standing still on the ground, no input for >1 s | Essential (MVP) |
| 2 | Walk | Moving at walk speed (2.2 m/s) | Essential (MVP) |
| 3 | Scurry | Moving at run speed (3.8 m/s, full joystick deflection) | Essential (MVP) |
| 4 | Turn | Turning in place or turning while moving (blends with Walk/Scurry) | Essential (MVP) |
| 5 | Peck | Pecking seeds (player-initiated or NPC, §E.6 / §G.3) | Essential (MVP) |
| 6 | Takeoff | Launching from ground (after 1 s run-up) or from perch (instant) | Essential (MVP) |
| 7 | Flap | Powered flight (wing beats, 7 m/s) | Essential (MVP) |
| 8 | Glide | Unpowered glide (wings held out, descending) | Essential (MVP) |
| 9 | Land | Automatic landing on approach (flare, feet down) | Essential (MVP) |
| 10 | Perch idle | Stationary on a perch; can look around | Essential (MVP) |
| 11 | Hit | Being eliminated — the moment of the hit, before the elimination effect (brief flinch) | Essential (MVP) |
| 12 | Eliminated | Elimination effect — the pigeon poofs into feathers (see §F.5); the body does not remain | Essential (MVP) |
| 13 | Drink | Drinking at a water point | Essential (MVP) |
| 14 | Scatter | Startled hop + wing-flutter away from a cause | Essential (MVP) |
| 15 | Scope / Aim | Aiming pose (head up, body still, Seedshot raised — see §F) | Essential (MVP) |
| 16 | Rest | Sitting, wings folded (flavour, §E.5) | Essential (MVP) |

**Blending rules (design level).** Walk ↔ Scurry blends over the 0.4 s acceleration window. Ground ↔ Takeoff ↔ Flap is a hard cut at the moment of lift-off (the takeoff clip plays once, then Flap loops). Flap ↔ Glide blends over 0.3 s. Glide/Flap → Land is triggered by the automatic landing and plays the Land clip once, then Idle or Walk. Perch idle → Takeoff is instant with no blend. Hit → Eliminated is a single chain: a 0.2 s flinch, then the feather poof. These are proposals for Phase 4 to implement and tune.

### E.8 Essential (MVP) vs. future enhancements

| Feature | MVP / Future | Rationale |
|---|---|---|
| Walk, scurry, turn | Essential (MVP) | Core ground movement; the identification game needs all three speeds |
| Takeoff, flap, glide, land | Essential (MVP) | Core flight; without it there is no repositioning or escape |
| Perch idle, perch takeoff | Essential (MVP) | Perches are the observation posts; without them the scope game has no vantage |
| Peck, scatter | Essential (MVP) | Disguise and flock behaviour; without them humans cannot blend in |
| Drink, rest | Essential (MVP) — Phase 4 production set (placeholders in Phase 3) | Disguise behaviour; the finished clips ship in Phase 4 (§E.7) |
| Idle, hit, eliminated, scope/aim | Essential (MVP) | Minimum feedback and readability |
| Swimming | Future — post-MVP | No water deep enough on the MVP rooftop map to need it |
| Climbing (walls, pipes) | Future — post-MVP | Flight already covers vertical movement on the MVP map; climbing would add a second vertical system |
| Emotes (head-bob, wing-wave, dance) | Future — post-MVP | Fun, but a tell if overused; keep the MVP readable first, add emotes as cosmetics later |
| Carrying / dropping objects | Future — post-MVP | No scoring or objective need in the MVP |
| Double-jump / dash | Future — not planned | Would break the pigeon readability the game depends on; do not add without a new design review |
| Perch-to-perch hop (short, non-flight) | Future — post-MVP | Nice-to-have; walking + flight cover it in the MVP |

---

## F. Aiming and elimination system

### F.1 Overview — what elimination is (and is not)

Elimination is the only way to score in the MVP (see §H). There is no melee, no trap, and no area effect in the MVP. Elimination is a single, deliberate, ranged act: observe, decide, aim, fire once, and live with the result for 8 s. That deliberateness is the balance of the whole game — if firing were free, players would shoot every pigeon and the identification game would collapse.

The MVP elimination tool is the **Seedshot** — **PROPOSED — AWAITING USER APPROVAL**. Its complete gameplay behaviour is defined in §F.2–§F.8 below, in one place. Every other section of this draft uses the same Seedshot numbers; there is no second, different Seedshot anywhere in this draft.

### F.2 Seedshot — complete gameplay definition

**Seedshot as the MVP elimination tool** — **PROPOSED — AWAITING USER APPROVAL** — is defined completely here. All five baseline rules that touch Seedshot (Seedshot as the tool; +100 correct; −50 wrong) are proposals, not approvals, and are labelled as such everywhere they appear.

#### F.2.1 Concept / fiction

The Seedshot is a small, pigeon-carried pellet launcher. In fiction it fires a single hard seed pellet — fast, visible as a brief tracer, gone in an instant. It is not a gun in the human sense: it is a pigeon-sized tool, held under the wing, raised to aim. The fiction matters for the art direction (Section K in the full GDD): the Seedshot should read as a pigeon tool, not as a copied weapon from the reference game. No real-world weapon name, model, or branding is used.

#### F.2.2 Controls

| Control | Behaviour | Status |
|---|---|---|
| Hold Aim | Hold the Aim button to enter scope view; release to return to third-person hip view | **PROPOSED — AWAITING USER APPROVAL** |
| Tap Seedshot button | Tap the Seedshot button to fire one Seedshot pellet (if the 8 s cooldown has expired) | **PROPOSED — AWAITING USER APPROVAL** |
| Fire while not scoped (hipfire) | Allowed, with 8° spread (§F.3) | **PROPOSED — AWAITING USER APPROVAL** |
| Fire while scoped | Allowed, with 1.5° spread (§F.3) | **PROPOSED — AWAITING USER APPROVAL** |
| Seedshot button during cooldown | Ignored (with a small "cooling down" feedback pulse on the Seedshot button) | **PROPOSED — AWAITING USER APPROVAL** |
| Fire while flying / gliding | Not allowed in MVP — the pigeon must be on the ground or perched to fire | **PROPOSED — AWAITING USER APPROVAL** |
| Fire while scurrying | Not allowed — the pigeon must stop (walk speed or slower) to fire | **PROPOSED — AWAITING USER APPROVAL** |

**Hold Aim to scope, tap the Seedshot button** — **PROPOSED — AWAITING USER APPROVAL** — is the complete control scheme for elimination. There is no toggle-aim in the MVP (hold only), so scoping is always a deliberate, sustained act — and a sustained act is observable by others (§F.7). The Aim button is held with one thumb; the Seedshot button is tapped with the other. Releasing Aim returns to third-person hip view immediately, with a 0.3s re-entry delay before scoping again (see §F.2.4).

#### F.2.3 Range, cooldown, ammunition

| Rule | Value | Status |
|---|---|---|
| Range | 30 m (maximum) | **PROPOSED — AWAITING USER APPROVAL** |
| Cooldown | 8 s between shots (1 shot per 8 s) | **PROPOSED — AWAITING USER APPROVAL** |
| Ammunition | No ammunition limit (no ammo, no reload, no pickup) | **PROPOSED — AWAITING USER APPROVAL** |
| Shot beyond 30 m | No shot — the pellet does not travel beyond 30 m; a target beyond 30 m cannot be hit | **PROPOSED — AWAITING USER APPROVAL** |

**Range 30 m** — **PROPOSED — AWAITING USER APPROVAL** — is the hard maximum. The Seedshot pellet travels up to 30 m and then stops. A pigeon at 30.1 m cannot be hit, however good the aim. This prevents cross-map sniping on the MVP map and forces the player to close distance — and closing distance is itself a risk, because it puts the player inside the flock where others can see them.

**Cooldown 8 s** — **PROPOSED — AWAITING USER APPROVAL** — is one shot per 8 s. The cooldown starts the moment a shot is fired, hit or miss, correct or wrong. The cooldown is shown as a radial cooldown on the HUD around the Seedshot button (exact HUD layout is Section J). Firing during cooldown is ignored. The 8 s window is the game's heartbeat: after every shot, the shooter is defenceless and visible for 8 s, and every other player knows it.

**No ammunition limit** — **PROPOSED — AWAITING USER APPROVAL**. There is no ammo, no reload, and no pickup. The cooldown *is* the limiting resource. This keeps the MVP simple (no ammo economy to balance) and keeps the decision purely about *when* and *whom* to shoot, not about conserving bullets.

#### F.2.4 Scope behaviour

| Rule | Value | Status |
|---|---|---|
| Scope zoom | 2.5× | **PROPOSED — AWAITING USER APPROVAL** |
| Scope-in time | 0.6 s (transition from third-person to scope view) | **PROPOSED — AWAITING USER APPROVAL** |
| Movement while scoped | Slowed to 1.0 m/s (walk only; no scurry, no flight, no takeoff while scoped) | **PROPOSED — AWAITING USER APPROVAL** |
| Scope presentation | Circular vignette (scope view is a circle, edges darkened) | **PROPOSED — AWAITING USER APPROVAL** |
| Sway | Slight sway while scoped, which steadies after 1 s still (no movement input for 1 s) | **PROPOSED — AWAITING USER APPROVAL** |
| Scope-out | Release Aim → immediate return to third-person; 0.3s re-entry delay before the player can scope again (prevents scope flicker) | **PROPOSED — AWAITING USER APPROVAL** |

**Scope zoom 2.5×, scope-in 0.6 s** — **PROPOSED — AWAITING USER APPROVAL** — are the scope numbers. Holding Aim starts a 0.6 s transition: the camera moves from third-person behind the pigeon to first-person/scope view (APPROVED camera, A.2), the view zooms to 2.5×, and the circular vignette closes in. The player cannot fire during the 0.6 s transition — the shot must wait until the scope is fully in. This makes scoping a commitment: 0.6 s of vulnerability before the player can even shoot.

**Movement slowed to 1.0 m/s while scoped** — **PROPOSED — AWAITING USER APPROVAL**. A scoped pigeon can still walk slowly (1.0 m/s), but cannot scurry, fly, or take off while scoped. Releasing Aim restores normal movement immediately. The slow movement is both a balance rule and a tell: a pigeon creeping at 1.0 m/s with its head up is visibly aiming.

**Sway steadying after 1 s still** — **PROPOSED — AWAITING USER APPROVAL**. While scoped, the view has a slight sway (a slow drift of the aim point). If the player holds completely still — no movement input — for 1 s, the sway steadies to near-zero and the shot is at its most accurate (the 1.5° scoped spread, §F.3). Moving, or firing before the 1 s still, keeps the sway. This rewards patience and stillness, and it punishes snap-shots — which is exactly the skill the identification game should reward.

#### F.2.5 Accuracy

| Rule | Value | Status |
|---|---|---|
| Hipfire spread | 8° | **PROPOSED — AWAITING USER APPROVAL** |
| Scoped spread | 1.5° | **PROPOSED — AWAITING USER APPROVAL** |
| Damage falloff | None within 30 m (a hit at 5 m and a hit at 29 m eliminate equally) | **PROPOSED — AWAITING USER APPROVAL** |
| Headshot / weak-point bonus | None in MVP | **PROPOSED — AWAITING USER APPROVAL** |

**Hipfire spread 8° / scoped spread 1.5°** — **PROPOSED — AWAITING USER APPROVAL** — are the accuracy numbers. Hipfire (third-person, not scoped) is deliberately inaccurate: at 30 m an 8° spread is wide enough that a hipfire shot at a single pigeon in a flock is as likely to hit a neighbour as the intended target. Scoped fire at 1.5° is precise enough to pick one pigeon out of a flock at 30 m — *if* the player has steadied for 1 s. The accuracy gap is the reason to scope, and the scope's costs (0.6 s in, 1.0 m/s movement, glint — §F.7) are the price of that accuracy.

**No falloff within 30 m, no shot beyond 30 m** — **PROPOSED — AWAITING USER APPROVAL**. There is no damage falloff: elimination is binary — a hit eliminates, a miss does not. There is no partial damage, no health, and no headshot bonus in the MVP. This keeps hit resolution simple and server-authoritative (see §F.4).

#### F.2.6 Hit detection (design level)

| Rule | Value | Status |
|---|---|---|
| Hit-detection model | Server-authoritative raycast at the fire moment | **PROPOSED — AWAITING USER APPROVAL** |
| Line of sight | Target must be in line of sight at the fire moment; a target behind solid cover cannot be hit | **PROPOSED — AWAITING USER APPROVAL** |
| What the raycast checks | The shooter's aim direction (with spread applied) against the target pigeon's capsule; the first pigeon or solid surface the ray meets is the result | **PROPOSED — AWAITING USER APPROVAL** |
| Client-reported hits | Not trusted — the server validates the shot (position, facing, cooldown, range, line of sight) before applying an elimination or penalty | **PROPOSED — AWAITING USER APPROVAL** |
| Networking architecture | Not selected here — Phase 2 | — |

**Server-authoritative raycast at the fire moment** — **PROPOSED — AWAITING USER APPROVAL** — is the design-level hit rule. When the player taps Fire, the game performs a single raycast from the shooter's aim point in the aim direction (with the hipfire 8° or scoped 1.5° spread applied as a random offset within the cone). The ray travels up to 30 m. The first thing it meets decides the outcome: a pigeon capsule (human or NPC), or solid geometry (a miss — the pellet hits the wall/roof). There is no projectile that travels over time in the MVP and no leading a moving target beyond the spread and the sway; the shot is resolved at the fire moment.

**Line of sight is required** — **PROPOSED — AWAITING USER APPROVAL**. A target behind a solid AC unit, ledge, or wall cannot be hit, even if the shooter can see a wing or tail sticking out — the raycast must meet the target's capsule, not just any part of the model. A target partially behind cover is hittable only on the exposed part of its capsule. This is a design rule for Phase 2/3 to implement; the exact capsule size is a Phase 3 tuning value.

**Server authority (design requirement, not architecture).** The server validates every shot before any elimination or penalty is applied: that the shooter was alive and not in spawn grace, that the 8 s cooldown had expired, that the target was within 30 m and in line of sight, and that the aim direction is consistent with the shooter's reported position and facing. Client-reported scores are never trusted (Master Plan §4.3). *How* the server is built — engine, transport, hosting — is Phase 2 and is not selected here.

#### F.2.7 Elimination feedback (correct target)

| Feedback | Behaviour | Status |
|---|---|---|
| Target effect | Target poofs into feathers (feather burst, body does not remain) | **PROPOSED — AWAITING USER APPROVAL** |
| Score float | "+100" floats up from the elimination point | **PROPOSED — AWAITING USER APPROVAL** |
| Sound cue | Distinct correct-elimination sound cue (original audio; Phase 8) | **PROPOSED — AWAITING USER APPROVAL** |
| Elimination feed | **No elimination feed in the MVP.** Eliminations are announced only to the shooter and the eliminated player (§J.4) | **PROPOSED — AWAITING USER APPROVAL** |
| Shooter feedback | Brief confirmation flash on the shooter's HUD + streak indicator update (see §H) | **PROPOSED — AWAITING USER APPROVAL** |
| Target feedback | Target sees an elimination screen and the 5 s respawn countdown (see §F.6) | **PROPOSED — AWAITING USER APPROVAL** |

**Correct elimination: +100 points** — **PROPOSED — AWAITING USER APPROVAL**. The full scoring rule is in §H.1; the feedback here is the *presentation* of that +100: a feather poof (the target disappears into a burst of feathers — no body, no gore, readable at a distance), a "+100" float rising from the spot, and a sound cue. Every player in the match sees the feather poof if they have line of sight to it — but there is no elimination-feed line: there is no elimination feed in the MVP (§J.4), so an elimination is private information, and the flock scatters (§G.6) in response.

#### F.2.8 Wrong-target feedback and penalty

| Feedback | Behaviour | Status |
|---|---|---|
| Penalty | −50 points | **PROPOSED — AWAITING USER APPROVAL** |
| Visual | Red flash on the shooter's screen | **PROPOSED — AWAITING USER APPROVAL** |
| Message | "Innocent!" message on the shooter's screen | **PROPOSED — AWAITING USER APPROVAL** |
| Score float | "−50" floats up from the elimination point (red) | **PROPOSED — AWAITING USER APPROVAL** |
| Streak | Streak reset to zero (see §H.1) | **PROPOSED — AWAITING USER APPROVAL** |
| Target effect | NPC also poofs into feathers (same effect as a correct elimination, so the poof itself does not reveal whether the target was human) | **PROPOSED — AWAITING USER APPROVAL** |
| Elimination feed | **No elimination feed in the MVP.** No other player is told whether the elimination was correct or wrong (§J.4) | **PROPOSED — AWAITING USER APPROVAL** |

**Wrong NPC / innocent elimination: −50 points** — **PROPOSED — AWAITING USER APPROVAL**. The penalty is deliberately half the reward: one wrong shot costs half a correct one, so a player who shoots at random loses points on average: the shooter cannot target their own pigeon, so a random shot hits another human only 5 times in 35 targetable birds at 6 humans + 30 NPCs (5/35 = 14.29%; 3 in 27, 11.11%, at 4 players; 7 in 43, 16.28%, at 8 players — see §C.1), for an expected value of −28.57 points per random shot at 6 players (−33.33 at 4; −25.58 at 8). The "Innocent!" message and red flash are shown *only* to the shooter; other players see the same feather poof as for a correct elimination and no elimination-feed line, so they cannot tell from the effect alone whether the shooter was right. The shooter's streak resets to zero (§H.1). The 8 s cooldown still applies after a wrong shot.

#### F.2.9 Limitations

| Limitation | Rule | Status |
|---|---|---|
| No shot beyond 30 m | Pellet stops at 30 m; no hit beyond range | **PROPOSED — AWAITING USER APPROVAL** |
| No ammunition | No ammo, no reload, no pickup | **PROPOSED — AWAITING USER APPROVAL** |
| Cooldown prevents spam | 1 shot per 8 s, hit or miss, correct or wrong | **PROPOSED — AWAITING USER APPROVAL** |
| No firing while flying / gliding / scurrying | Must be on ground or perched, at walk speed or slower | **PROPOSED — AWAITING USER APPROVAL** |
| No firing during the 0.6 s scope-in | Shot waits until the scope is fully in | **PROPOSED — AWAITING USER APPROVAL** |
| Scope glint counterplay | A scoped pigeon's scope glints for 0.5 s (see §F.7) | **PROPOSED — AWAITING USER APPROVAL** |
| No aim assist in MVP | No aim assist, no magnetism, no snap-to-target in MVP | **PROPOSED — AWAITING USER APPROVAL** |
| No lock-on in MVP | There is no lock-on mechanic at all in the MVP | **PROPOSED — AWAITING USER APPROVAL** |

**No aim assist in MVP** — **PROPOSED — AWAITING USER APPROVAL** — is explicit. There is no aim assist, no magnetism, and no snap-to-target in the MVP. Whether any aim assist is needed for touch controls is a **Phase 10 tuning question**, to be decided after device testing — not a design decision for this draft. Similarly, there is **no lock-on in the MVP**, so the question of "a targeted pigeon moving >3 m in 0.5 s breaks the lock" does not arise: there is no lock to break. A moving target is harder to hit because the shooter must track it through the sway and the spread, not because a lock breaks.

#### F.2.10 Balance implications

- **The 8 s cooldown is the primary balance lever.** It prevents spam, makes every shot a decision, and creates the 8 s vulnerability window that other players can exploit. If playtesting shows too much or too little shooting, the cooldown is the first number to tune — before range or spread.
- **Range 30 m forces closing distance.** The MVP map (Section I) must be small enough that 30 m is a meaningful fraction of it — a player should usually be within 30 m of *some* pigeons, but not of *all* of them. If the map is too large, 30 m makes the game passive; if too small, 30 m makes it a shooting gallery. Map size and range must be tuned together in Phase 3.
- **Scoped accuracy vs. scope cost.** The 1.5° scoped spread is the reward for the 0.6 s scope-in, the 1.0 m/s movement cap, the 1 s still-to-steady, and the 0.5 s glint. If scoping is too strong, the glint duration or the scope-in time is the lever; if too weak, the spread is the lever.
- **−50 vs. +100 sets the guessing threshold.** At +100 / −50 — **PROPOSED — AWAITING USER APPROVAL** for both numbers — a player needs to be more than 33% sure before shooting is profitable on average (expected value: p × 100 − (1 − p) × 50 > 0 when p > 1/3). That is the intended design: shoot when you have a real reason, not a hunch. A random target's hit probability (11.11–16.28%, §C.1) is far below that 33% threshold, so random shooting loses on average at every player count.

### F.3 Aiming controls and scope behaviour (summary — see §F.2 for the complete definition)

This section is a summary only. The complete Seedshot definition is §F.2; if this summary and §F.2 ever disagree, §F.2 governs.

- Third-person hip view by default (APPROVED, A.2). Hold Aim to enter scope view; release to return.
- Scope zoom 2.5×, scope-in 0.6 s, movement slowed to 1.0 m/s while scoped, circular vignette, slight sway that steadies after 1 s still — all **PROPOSED — AWAITING USER APPROVAL** (see §F.2.4).
- Tap Fire to fire one pellet. Hipfire spread 8°, scoped spread 1.5° — **PROPOSED — AWAITING USER APPROVAL** (see §F.2.5).
- Cooldown 8 s, shown as a radial cooldown on the HUD — **PROPOSED — AWAITING USER APPROVAL** (see §F.2.3).

### F.4 Hit detection (summary — see §F.2.6 for the complete definition)

- Server-authoritative raycast at the fire moment — **PROPOSED — AWAITING USER APPROVAL**.
- Target must be in line of sight; first pigeon or solid surface met decides the outcome — **PROPOSED — AWAITING USER APPROVAL**.
- Networking architecture is not selected here — Phase 2.

### F.5 Elimination feedback (summary — see §F.2.7–§F.2.8)

- Correct: feather poof, "+100" float, sound cue — **PROPOSED — AWAITING USER APPROVAL** (the +100 itself is **PROPOSED — AWAITING USER APPROVAL**; there is no elimination feed in the MVP — §J.4).
- Wrong: red flash, "Innocent!" message, "−50" float, streak reset — **PROPOSED — AWAITING USER APPROVAL** (the −50 itself is **PROPOSED — AWAITING USER APPROVAL**).

### F.6 Respawn and spawn grace (elimination context)

| Rule | Value | Status |
|---|---|---|
| Respawn delay | 5 s after elimination | **PROPOSED — AWAITING USER APPROVAL** |
| Spawn point | Random spawn (from the map's spawn set; see Section I) | **PROPOSED — AWAITING USER APPROVAL** |
| Spawn grace | 3 s: cannot be eliminated, cannot eliminate | **PROPOSED — AWAITING USER APPROVAL** |
| Grace presentation | Spawn-grace pigeon is visibly marked to itself (HUD timer) but not labelled to others as "grace" — other players see a normal pigeon, and a shot at a graced bird resolves exactly as a miss, with no feedback that distinguishes it from a miss | **PROPOSED — AWAITING USER APPROVAL** |

**Respawn 5 s, random spawn, 3 s spawn grace** — **PROPOSED — AWAITING USER APPROVAL** for all three numbers. The eliminated player waits 5 s (elimination screen + countdown), then respawns at a random spawn point with 3 s of grace: during grace they cannot be eliminated and cannot eliminate. Grace prevents spawn-camping — a shooter cannot wait at a spawn point and farm the same player — and it gives the respawned player 3 s to orient, blend into a nearby flock, and move. Grace does not make the player invisible or intangible to NPCs; it only blocks elimination in both directions. A player who fires during grace treats the shot as a miss: the 8 s cooldown still starts, nothing is hit, and no feedback distinguishes a graced target from a miss — a shot at a graced bird looks exactly like a shot that hit nothing.

### F.7 Counterplay

| Counterplay | How it works | Status |
|---|---|---|
| Scope glint | A scoped pigeon's scope glints (a brief bright flash visible to others) for 0.5 s when the scope completes its 0.6 s scope-in | **PROPOSED — AWAITING USER APPROVAL** |
| Slow scoped movement | A scoped pigeon moves at most 1.0 m/s, so it cannot dodge while aiming | **PROPOSED — AWAITING USER APPROVAL** |
| 8 s vulnerability | After any shot, the shooter cannot fire for 8 s | **PROPOSED — AWAITING USER APPROVAL** |
| Movement defeats aim | A target that keeps moving forces the shooter to track through sway and spread; there is no lock-on and no aim assist in MVP to compensate | **PROPOSED — AWAITING USER APPROVAL** |
| Flock cover | Standing inside a flock means a missed shot may hit an NPC (penalty for the shooter) and the shooter's poof is one among many pigeons | **PROPOSED — AWAITING USER APPROVAL** |
| Scatter | A shot within 15 m scatters nearby pigeons (§E.6 / §G.5), breaking the shooter's sight picture | **PROPOSED — AWAITING USER APPROVAL** |
| Perch risk | A perched, scoped pigeon has a vantage but is silhouetted and stationary on its perch — the easiest target in the game | **PROPOSED — AWAITING USER APPROVAL** |

**Scope glint for 0.5 s** — **PROPOSED — AWAITING USER APPROVAL** — is the primary counterplay to scoping. When a player's scope finishes its 0.6 s scope-in, the scope glints: a brief bright flash, visible to any other player with line of sight, lasting 0.5 s. The glint does not reveal *who* is scoping (no name, no outline) — it reveals *where* a scope is. A player who sees a glint knows someone is aiming from that spot, and can scatter, take cover, or aim back. The glint fires once per scope-in (not continuously while scoped), so a player who stays scoped does not keep glinting — but releasing and re-scoping glints again. This makes repeated scoping costly and rewards the player who scopes once, steadies, fires, and leaves.

**No aim assist, no lock-on** — **PROPOSED — AWAITING USER APPROVAL** — is repeated here because it is a counterplay rule as much as an accuracy rule: the target's best defence is movement, and the game does not help the shooter track it.

### F.8 Balance considerations (summary)

| Balance lever | What it controls | First tuning move if off |
|---|---|---|
| Cooldown 8 s | Shooting frequency; vulnerability window | Shorten if matches feel passive; lengthen if shooting feels spammy — **PROPOSED — AWAITING USER APPROVAL** |
| Range 30 m | Engagement distance; cross-map sniping | Shorten if sniping dominates; lengthen if players cannot find shots — **PROPOSED — AWAITING USER APPROVAL** |
| Scoped spread 1.5° vs. hipfire 8° | Reward for scoping vs. cost of scoping | Widen scoped spread if scoping is too strong; narrow if too weak — **PROPOSED — AWAITING USER APPROVAL** |
| Scope-in 0.6 s + glint 0.5 s | Cost of scoping; counterplay window | Lengthen scope-in / glint if scopers are too safe — **PROPOSED — AWAITING USER APPROVAL** |
| +100 / −50 | Guessing threshold (profitable above 33% certainty) | Raise the penalty if random shooting is profitable; lower it if players never shoot — **PROPOSED — AWAITING USER APPROVAL** for both numbers |
| Spawn grace 3 s | Spawn-camping protection | Lengthen if spawn-camping appears in testing — **PROPOSED — AWAITING USER APPROVAL** |
| Flight stamina 6 s / recharge 4 s | Repositioning frequency | Shorten stamina if flight dominates; lengthen recharge if players fly too often — **PROPOSED — AWAITING USER APPROVAL** |

All balance numbers in this table are proposals. None is tuned by playtesting yet; Phase 3 (greybox) and Phase 10 (device tuning) are where tuning happens, against the acceptance test in §G.7 and the match-flow test in the full GDD.

---

## G. NPC AI design

### G.1 Design intent

NPC pigeons are the game. If NPCs are obviously robotic, the identification game is trivial: shoot the one that moves like a human. If NPCs are indistinguishable from humans, the game is unfair: no observation can ever be confident. The design target is the middle: NPCs must be *convincing enough* that a new player cannot be sure, and *imperfect enough* that a skilled observer can build a case over time. That is why this section defines a state machine, flocking, personality variation, and deliberate imperfections — not a single "wander" behaviour.

NPC counts, by match size, are: 24 NPCs with 4 humans, 30 with 6 humans, 36 with 8 humans — **PROPOSED — AWAITING USER APPROVAL** for all three counts. The ratio is 6 NPCs per human at 4 players, 5 at 6 players, and 4.5 at 8 players, so identification gets slightly easier as lobbies grow (see §C.1).

### G.2 State machine

NPCs run a finite state machine. Every NPC is always in exactly one state. Transitions are timer-driven, event-driven, or both. The states are:

| State | What the NPC does | Entry / exit |
|---|---|---|
| Idle | Stands still, looks around (slow head turns), occasional single step | Entry: after landing, after pecking, on a timer. Exit: timer expires → Peck/Forage or Wander; startled → Startled/Scatter |
| Peck / Forage | Head-bob pecking at a seed pile or ground spot, 2–6 s per bout | Entry: from Idle or Wander when near a seed pile. Exit: bout timer ends → Idle or Wander; startled → Startled/Scatter |
| Wander | Walks slowly (1.5–2.2 m/s) toward a nearby point (seed pile, flock centre, or random nearby spot) | Entry: from Idle or Peck/Forage. Exit: arrives → Idle or Peck/Forage; startled → Startled/Scatter; timer expires → Perch or Takeoff/Fly |
| Perch | Flies or walks to a perch point, then Perch idle (stationary, looking around) | Entry: from Wander or Takeoff/Fly. Exit: timer expires → Takeoff/Fly or Land (hop down); startled → Startled/Scatter (hop off, then Flee) |
| Flee | Fast ground scurry (3.0–3.8 m/s) away from a threat, for 2–4 s, then Idle or Wander | Entry: from any ground state when startled by a close threat (see §G.5). Exit: timer ends or distance from threat >8 m → Idle or Wander |
| Takeoff / Fly | Takes off (with the same visible takeoff as a human: run-up or perch jump) and flies to another area (5–15 m away), then Land | Entry: from Wander or Perch on a timer, or from Flee if the threat persists. Exit: arrives → Land |
| Land | Automatic landing on approach (same landing animation as a human), then Idle | Entry: from Takeoff/Fly. Exit: landing completes → Idle |
| Startled / Scatter | Short hop + wing-flutter away from the cause, 0.5–1 s, then Flee or Idle | Entry: sprint within 2 m, or a shot fired within 15 m (see §G.5). Exit: scatter completes → Flee (if the cause persists) or Idle/Wander |

All timers and speeds in the table above are **PROPOSED — AWAITING USER APPROVAL**.

**Greybox NPC (Phase 3) vs full NPC AI (Phase 5).** The Phase 3 greybox prototype uses a placeholder NPC with only five states — Idle, Peck/Forage, Wander, Perch, and Startled/Scatter (a hop on foot) — enough for humans to hide among and for the loop to be tested. The full 8-state machine above (adding Flee, Takeoff/Fly, and Land), personality seeds, ±20% timer jitter, and the 10-second test (§G.7) are Phase 5 work. Phase 3 proves the loop with greybox NPCs; Phase 5 makes them believable.

**State-machine rules (design level).**

- **No state is permanent.** Every state has a timer or an exit event, so no NPC ever stands in one place for a whole 5:00 match — **PROPOSED — AWAITING USER APPROVAL** for the match duration. The longest any NPC stays in one state is the Perch timer (see §G.3).
- **Transitions are visible.** A state change is always accompanied by its animation (takeoff, landing, scatter hop). There is no silent teleport between states.
- **Humans share the same visible states.** A human walking, pecking, perching, or flying uses the same animation states (§E.7) as an NPC in the corresponding state. That shared vocabulary is what makes blending possible.
- **Server-side simulation (design requirement).** NPC state is simulated authoritatively (on the server, in the final architecture) so all players see the same NPC in the same state. The exact synchronisation method is Phase 2 / Phase 5 — this draft does not select it.

### G.3 Activity cycles — feeding, resting, flying, wandering

NPC activity is organised as cycles, not as a fixed schedule. Each NPC continuously cycles through feeding, resting, wandering, and flying, with timers drawn per cycle.

| Cycle element | Timer / frequency | Status |
|---|---|---|
| Peck / Forage bout | 2–6 s per bout (3–8 pecks per bout), then Idle or Wander | **PROPOSED — AWAITING USER APPROVAL** |
| Idle pause between activities | 1–4 s | **PROPOSED — AWAITING USER APPROVAL** |
| Wander leg | Walk 3–8 s toward a nearby point, then Idle or Peck | **PROPOSED — AWAITING USER APPROVAL** |
| Perch stay | 8–20 s on a perch, then fly or hop down | **PROPOSED — AWAITING USER APPROVAL** |
| Flight between areas | Every 30–90 s per NPC (on average), fly 5–15 m to another area | **PROPOSED — AWAITING USER APPROVAL** |
| Rest (ground sit) | 5–12 s, roughly once per 2 minutes per NPC | **PROPOSED — AWAITING USER APPROVAL** |
| Drink | 2–4 s at a water point, roughly once per 2 minutes per NPC | **PROPOSED — AWAITING USER APPROVAL** |

**Feeding.** Feeding is the most common NPC activity: peck bouts of 2–6 s — **PROPOSED — AWAITING USER APPROVAL** — at seed piles, separated by 1–4 s idle pauses — **PROPOSED — AWAITING USER APPROVAL**. An NPC that is feeding is stationary and head-down, which is also the hardest state to read — a feeding NPC and a feeding human look the same. That is intentional: seed piles are the safest place to hide.

**Resting.** Resting is a ground sit of 5–12 s — **PROPOSED — AWAITING USER APPROVAL** — roughly once per 2 minutes per NPC. A resting NPC is stationary, wings folded, and does not react to slow approach (§G.5). Resting is the NPC equivalent of the human rest state (§E.5).

**Flying.** Each NPC flies between areas every 30–90 s on average — **PROPOSED — AWAITING USER APPROVAL** — travelling 5–15 m. Flight is the most visible NPC behaviour and the most human-like, because the takeoff and landing are the same visible events as a human's. An NPC that flies too often looks restless; one that never flies looks planted. The 30–90 s band is the tuning range for that balance.

**Wandering.** Wander legs of 3–8 s — **PROPOSED — AWAITING USER APPROVAL** — move the NPC a few metres toward a seed pile, a flock centre, or a random nearby point. Wandering is what keeps the flock from standing still: over a minute, the flock drifts across the rooftop.

### G.4 Flocking and group movement

| Rule | Value | Status |
|---|---|---|
| Flocking model | Loose flocking — no rigid formation, no leader | **PROPOSED — AWAITING USER APPROVAL** |
| Attraction | NPCs drift toward the nearest seed pile or the flock centre | **PROPOSED — AWAITING USER APPROVAL** |
| Spacing | Keep 0.5–1.5 m from the nearest other pigeon | **PROPOSED — AWAITING USER APPROVAL** |
| Flock size | Flocks form naturally around seed piles (typically 4–12 pigeons per pile on the MVP map) | **PROPOSED — AWAITING USER APPROVAL** |
| Flock movement | The flock centre drifts slowly as individuals wander; the flock does not move as a unit | **PROPOSED — AWAITING USER APPROVAL** |

**Loose flocking** — **PROPOSED — AWAITING USER APPROVAL** — means three rules and nothing more: (1) drift toward the nearest seed pile or the flock centre, (2) keep 0.5–1.5 m spacing from the nearest other pigeon, (3) no rigid formation and no leader. There is no V-formation, no synchronised turning, and no flock-wide direction. Each NPC makes its own decision within those three rules, so the flock looks organic: pigeons arrive at a pile at different times, jostle for spacing, leave at different times, and the flock centre drifts.

**Spacing (0.5–1.5 m)** — **PROPOSED — AWAITING USER APPROVAL** — is enforced by the same soft push as human pigeon–pigeon collision (§E.4). An NPC that finds itself closer than 0.5 m to another pigeon steps sideways; one further than 1.5 m from every other pigeon drifts toward the nearest one. This keeps the flock dense enough to hide in and loose enough to read.

**Why loose, not tight.** A tight, synchronised flock would be easy to spot as "the NPCs" — and a human inside it would stand out by not synchronising. A loose flock lets a human join by simply walking to the pile and pecking, which is the core disguise of the game.

### G.5 Reactions to nearby players, danger, and elimination events

| Trigger | NPC reaction | Status |
|---|---|---|
| Slow approach (walk 2.2 m/s or slower, any distance) | Ignored — NPCs do not react | **PROPOSED — AWAITING USER APPROVAL** |
| Sprint within 2 m | Scatter (Startled/Scatter → Flee): hop + flutter away from the sprinter | **PROPOSED — AWAITING USER APPROVAL** |
| Shot fired within 15 m | Scatter: all NPCs within 15 m of the shot enter Startled/Scatter, then Flee or Idle | **PROPOSED — AWAITING USER APPROVAL** |
| Shot fired beyond 15 m | Ignored by NPCs beyond 15 m | **PROPOSED — AWAITING USER APPROVAL** |
| Elimination within 10 m (any elimination) | Scatter radius 10 m for 3 s: NPCs within 10 m scatter, then resume their previous activity after 3 s | **PROPOSED — AWAITING USER APPROVAL** |
| A pigeon landing nearby | Brief look (head turn toward the landing pigeon), then resume | **PROPOSED — AWAITING USER APPROVAL** |
| A scoped pigeon (glint) | No NPC reaction — NPCs do not react to glint (they cannot see it as a threat) | **PROPOSED — AWAITING USER APPROVAL** |

**Slow approach is ignored** — **PROPOSED — AWAITING USER APPROVAL**. An NPC does not react to a pigeon walking toward it at 2.2 m/s or slower, at any distance. This is the most important reaction rule: it means a human can walk into a flock without scattering it, which is the only way blending works. If NPCs scattered at every approach, the flock would be a tripwire and humans could never join it.

**Sprint within 2 m scatters** — **PROPOSED — AWAITING USER APPROVAL**. A pigeon scurrying within 2 m of an NPC startles it: the NPC enters Startled/Scatter (hop + flutter away), then Flee (fast scurry away for 2–4 s) or back to Idle. This is why scurrying is a tell (§E.2): a human who sprints through a flock scatters it, and the scatter is visible to every observer.

**A shot within 15 m scatters** — **PROPOSED — AWAITING USER APPROVAL**. Any shot fired within 15 m of an NPC scatters that NPC (and every NPC within 15 m of the shot). The scatter is the same hop + flutter, followed by Flee or Idle. A shot beyond 15 m is ignored by NPCs beyond that radius — distant gunfire does not empty the whole map.

**Elimination scatter (radius 10 m, 3 s)** — **PROPOSED — AWAITING USER APPROVAL**. Any elimination (correct or wrong) scatters NPCs within 10 m for 3 s: they scatter, then resume their previous activity after 3 s. The 3 s window is the "aftermath" — the flock is disturbed, the shooter is visible, and the next few seconds are the most dangerous in the match. After 3 s the flock settles and the game returns to observation.

**NPCs do not react to glint** — **PROPOSED — AWAITING USER APPROVAL**. NPCs have no response to a scope glint. Glint is a human-only signal (§F.7); NPCs cannot use it, and it does not scatter them.

### G.6 Behavioural variation — personality seeds

Every NPC is assigned a personality seed at match start. The seed is fixed for that NPC for the whole match (it does not change mid-match), and it biases the timers and distances in §§G.3–G.5. The three personalities are:

| Personality | Peck duration | Wander radius | Flee distance | Share of NPCs | Status |
|---|---|---|---|---|---|
| Bold | Longer peck bouts (4–6 s); stays at the pile | Small wander radius (stays near the pile) | Short flee (2 m, then returns quickly) | ~1/3 | **PROPOSED — AWAITING USER APPROVAL** |
| Shy | Shorter peck bouts (2–3 s); pauses often | Medium wander radius | Long flee (5–8 m, slow to return) | ~1/3 | **PROPOSED — AWAITING USER APPROVAL** |
| Greedy | Longest peck bouts (5–6 s); moves pile to pile | Large wander radius (travels between piles) | Medium flee (3–5 m) | ~1/3 | **PROPOSED — AWAITING USER APPROVAL** |

**Personality seeds** — **PROPOSED — AWAITING USER APPROVAL** — are the variation mechanism. Without them, every NPC would use the same timers and a skilled player could learn the "NPC rhythm" in one match. With them, the rhythm varies: a Bold NPC sits at a pile for a long time (and looks, to a casual observer, like a human who is hiding), a Shy NPC darts away at the slightest sprint (and looks, to a casual observer, like a human who is fleeing), and a Greedy NPC travels between piles (and looks like a human repositioning). The personalities do not change the *rules* — only the *timers and distances* — so the game stays fair: no NPC is faster, tougher, or worth more points than another.

**Per-NPC timer jitter.** On top of personality, every timer in §G.3 is jittered by ±20% per NPC per cycle — **PROPOSED — AWAITING USER APPROVAL**. Two Bold NPCs at the same pile will not peck in synchrony; their bouts start and end at different moments. Jitter is cheap and defeats the simplest form of pattern recognition (counting seconds).

### G.7 Difficulty and believability — the "10-second test"

**The 10-second test** — **PROPOSED — AWAITING USER APPROVAL** — is the believability acceptance test for NPCs: *a new player watching one NPC for 10 s should not be sure it is an NPC.* If a tester can point at an NPC after 10 s and say "that's definitely an NPC," the NPC has failed. If the tester says "I think it's an NPC, but I'm not sure," the NPC has passed. The test is run in Phase 5 against the greybox NPCs, and it is the gate for the NPC system — not a feeling, a test with a pass/fail.

**Deliberate imperfections** — **PROPOSED — AWAITING USER APPROVAL** — are the behaviours that make NPCs pass the test. NPCs are not perfect; they are imperfect in *human-like* ways:

| Imperfection | What it looks like | Why it helps |
|---|---|---|
| Occasional direction changes | An NPC mid-wander turns 90° for no visible reason, walks two steps, turns back | Humans change their minds; a pigeon that never changes direction looks scripted |
| Pauses | An NPC stops mid-wander for 1–2 s, looks around, then continues | Humans hesitate; a pigeon that walks in a perfectly steady line looks scripted |
| Double-pecks | An NPC pecks twice in quick succession, then pauses, then pecks again (instead of a steady rhythm) | Humans peck irregularly; a metronome peck is the easiest NPC tell in the genre |
| False starts | An NPC begins to take off (wings half-spread), then settles back down without flying | Humans abort actions; a pigeon that always completes every takeoff looks scripted |
| Looking at the player | An NPC occasionally turns its head toward a nearby human pigeon, holds for 0.5 s, then looks away | Humans look at each other; a pigeon that never looks at anyone looks blind |
| Uneven flock spacing | NPCs do not hold exact spacing; they drift to 0.4 m or 1.6 m before correcting | Perfect spacing is a grid; real flocks are messy |

These imperfections are *designed in*, not bugs. Phase 5 must not "fix" them. A bug report that says "this NPC paused for no reason" is not a bug — it is the design working.

**Difficulty tuning knobs for Phase 5.** The following are the knobs Phase 5 will tune, with their direction of effect. None is a final value here.

| Knob | Turn it up → | Turn it down → |
|---|---|---|
| Peck-bout length (§G.3) | NPCs look more settled / harder to distinguish while feeding | NPCs look more restless / easier to spot by movement |
| Wander frequency | Flock moves more; humans must keep moving to blend | Flock is calmer; a moving human stands out more |
| Flight frequency (30–90 s band) | More takeoffs/landings to watch; more chances to spot a human takeoff | Fewer flights; a flying pigeon is more suspicious |
| Scatter radius / duration (§G.5) | Shots disturb more of the map for longer; shooters are more exposed | Shots are quieter; shooters can fire with less consequence |
| Personality spread (§G.6) | More variation; harder to learn a single NPC rhythm | More uniform; easier to learn, but also easier for humans to mimic |
| Imperfection rate (§G.7) | NPCs look more human; identification is harder | NPCs look more mechanical; identification is easier |
| NPC count (24 / 30 / 36) | Denser puzzle; more cover, more noise | Sparser puzzle; each pigeon is more scrutinised — **PROPOSED — AWAITING USER APPROVAL** for all three counts |

**Difficulty is not a slider labelled Easy/Hard in the MVP.** There is one NPC difficulty in the MVP (the values in this section). A difficulty setting is a post-MVP feature (see §H.5).

---

### G.8 NPC replacement and the cosmetic pool

**NPC replacement — PROPOSED — AWAITING USER APPROVAL.** When an NPC is eliminated, a replacement NPC wanders in from off-map after ~10s (PROPOSED — AWAITING USER APPROVAL) and joins the nearest flock, so the NPC population stays at its starting count (24 / 30 / 36) for the whole match. Without replacement the flock would thin as NPCs are eliminated, the hiding ratio would decay, and the §I.4 rule "at least 2 NPCs at each pile at all times" would be unenforceable. Replacement NPCs are assigned a random personality seed (§G.7) and a random cosmetic from the same pool as players (below). A replacement takes ~10s to arrive, so a pile can be briefly thin after several eliminations — that brief thinning is itself a readable event, not a bug.

**Cosmetic pool — PROPOSED — AWAITING USER APPROVAL.** NPCs and human players draw cosmetics from the **same** pool at the **same** rates: the same 3 starter feather tints (Grey-blue, Warm brown, Pale cream), and post-MVP the same hats and trails. A cosmetic therefore carries no information about whether a pigeon is human — a hatted pigeon is as likely to be an NPC as a human, and a brown pigeon is as likely to be an NPC as a human. This is what makes the §M.1 rule ("never in a way that makes a pigeon harder or easier to identify") true in practice. The server assigns NPC cosmetics at match start; a client never learns which cosmetics belong to humans.

## H. Scoring and progression

### H.1 Full scoring table

All scoring numbers in this section are proposals. The two numbers that are also baseline rules — **+100 correct elimination** and **−50 NPC / innocent elimination** — are labelled **PROPOSED — AWAITING USER APPROVAL** on every appearance, including every row and summary below.

| Event | Points | Scope | Status |
|---|---|---|---|
| Correct human elimination | +100 | MVP | **PROPOSED — AWAITING USER APPROVAL** |
| Wrong NPC / innocent elimination | −50 | MVP | **PROPOSED — AWAITING USER APPROVAL** |
| Streak bonus: each consecutive correct elimination beyond the first | +25 per elimination (stacking: 2nd consecutive correct = +100 + 25 = +125; 3rd = +100 + 50 = +150; 4th = +100 + 75 = +175; and so on) | MVP | **PROPOSED — AWAITING USER APPROVAL** |
| Streak reset | Streak returns to zero on a wrong elimination or on being eliminated | MVP | **PROPOSED — AWAITING USER APPROVAL** |
| Assist (helping another player eliminate a human) | +25 | Post-MVP only | **PROPOSED — AWAITING USER APPROVAL** |
| Win bonus (finishing 1st when the match ends) | +50 | Post-MVP only | **PROPOSED — AWAITING USER APPROVAL** |
| Accuracy bonus | None — accuracy is shown, not scored, in MVP (see §H.2) | MVP | **PROPOSED — AWAITING USER APPROVAL** |
| Survival / time-alive bonus | None in MVP | — | **PROPOSED — AWAITING USER APPROVAL** |

**Correct human elimination: +100 points** — **PROPOSED — AWAITING USER APPROVAL**. This is the primary scoring event and one of the five baseline rules. It is awarded to the shooter at the moment the server validates the elimination (§F.2.6). The +100 is shown as a floating "+100" (§F.2.7) and added to the shooter's match score immediately.

**Wrong NPC / innocent elimination: −50 points** — **PROPOSED — AWAITING USER APPROVAL**. This is the primary penalty and one of the five baseline rules. It is applied to the shooter at the moment the server validates the elimination, with the red flash and "Innocent!" message (§F.2.8). The score can go below zero in a match — there is no floor at zero in the MVP — so a player who shoots recklessly can finish a match with a negative score. That is intentional: a negative score is honest feedback.

**Streak bonus: +25 per consecutive correct elimination beyond the first** — **PROPOSED — AWAITING USER APPROVAL**. The streak counts consecutive correct eliminations with no wrong elimination and no being eliminated in between. The first correct elimination in a streak earns +100 (no bonus). The second consecutive correct earns +100 + 25 = +125. The third earns +100 + 50 = +150. The fourth earns +100 + 75 = +175. In general, the *n*th consecutive correct elimination (n ≥ 2) earns +100 + 25 × (n − 1). The streak is shown on the HUD as a small flame / "×n" indicator next to the score (exact HUD layout is Section J). The streak resets to zero on a wrong elimination *or* on being eliminated — being eliminated breaks the streak even if the player did nothing wrong, because the streak is about uninterrupted success.

**Worked example (MVP scoring).** A player eliminates a human (+100, streak 1), then another human (+125, streak 2), then an NPC (−50, streak reset), then a human (+100, streak 1). Match score: 100 + 125 − 50 + 100 = +275. A player who eliminates three humans in a row without a mistake scores 100 + 125 + 150 = +375. The streak therefore rewards the player who is both accurate *and* careful — and it punishes the player who gets careless after two good shots.

**Assist +25 (post-MVP only)** — **PROPOSED — AWAITING USER APPROVAL**. An assist is defined for post-MVP as: damaging / scaring a human target (causing it to scatter or flee) within 5 s before another player eliminates it. The assist is worth +25 and does not affect the eliminator's +100. There is **no assist in the MVP** — **PROPOSED — AWAITING USER APPROVAL** — because the MVP has no damage or "scare" tracking to base an assist on, and adding it would complicate the server validation in Phase 6. Assist is a post-MVP feature, designed here so Phase 2 does not accidentally build a data model that cannot support it later.

**Win bonus +50 (post-MVP only)** — **PROPOSED — AWAITING USER APPROVAL**. A +50 bonus for finishing 1st when the match ends is a post-MVP feature, not an MVP feature. In the MVP, winning is the rank itself (see §H.3) and the score is the score — no bonus is added after the timer. The reason is scope: the MVP win condition is already "first to 300 points or highest at the timer" (see §H.3), and a win bonus would double-count the win. Post-MVP, when progression and retention matter more, the +50 win bonus can be added as a separate reward.

**What is *not* scored in the MVP.** No points for accuracy (§H.2), survival time, distance flown, seeds pecked, or time spent perched. Those are tracked for the results screen where stated, but they do not change the score. The MVP score is purely: correct eliminations, wrong eliminations, and streaks.

### H.2 Accuracy and performance scoring

| Metric | Shown on results screen? | Worth points in MVP? | Status |
|---|---|---|---|
| Accuracy % (shots hit ÷ shots fired) | Yes | No | **PROPOSED — AWAITING USER APPROVAL** |
| Correct eliminations (count) | Yes | Yes — via +100 each (see §H.1) | **PROPOSED — AWAITING USER APPROVAL** |
| Wrong eliminations (count) | Yes | Yes — via −50 each (see §H.1) | **PROPOSED — AWAITING USER APPROVAL** |
| Best streak (count) | Yes | No (the streak *bonus* is already in the score) | **PROPOSED — AWAITING USER APPROVAL** |
| Times eliminated (count) | Yes | No | **PROPOSED — AWAITING USER APPROVAL** |
| Shots fired (count) | Yes | No | **PROPOSED — AWAITING USER APPROVAL** |
| Final rank (1st–8th) | Yes | No (rank is the outcome, not a point bonus, in MVP) | **PROPOSED — AWAITING USER APPROVAL** |

**Accuracy % is shown on the results screen, with no points for accuracy in the MVP** — **PROPOSED — AWAITING USER APPROVAL**. Accuracy is shots hit (any pigeon, human or NPC) divided by shots fired, as a percentage. It is shown because it is the most useful feedback for a player who wants to improve — a player with 2 correct and 6 wrong has a different problem from a player with 2 correct and 0 wrong — but it is not scored, because scoring accuracy would double-reward the same shots and would encourage players not to shoot at all (a player who never fires has undefined accuracy and no score). The results screen shows accuracy alongside the counts, so the player can see *why* their score is what it is.

**Performance scoring (MVP).** There is no separate "performance score" in the MVP beyond the match score and the accuracy/counts above. A post-MVP performance rating (e.g. a letter grade, or a "Sharpest Eye" title for the most accurate player) is possible, but it is not designed here.

### H.3 Match ranking, win condition, and tie-break

| Rule | Value | Status |
|---|---|---|
| Human players | Minimum 4, recommended 6, maximum 8 | **PROPOSED — AWAITING USER APPROVAL** |
| NPC pigeons | 24 (4 humans), 30 (6 humans), 36 (8 humans) | **PROPOSED — AWAITING USER APPROVAL** |
| Match duration | 5:00 timer | **PROPOSED — AWAITING USER APPROVAL** |
| Win condition | First to 300 points, or highest score when the 5:00 timer ends | **PROPOSED — AWAITING USER APPROVAL** |
| Ranking | 1st–8th by match score (descending) | **PROPOSED — AWAITING USER APPROVAL** |
| Tie-break, in order | (1) Most correct eliminations; (2) fewest wrong eliminations; (3) earliest last correct elimination | **PROPOSED — AWAITING USER APPROVAL** |
| Early win | Match ends immediately when a player reaches 300 points | **PROPOSED — AWAITING USER APPROVAL** |
| Timer win | If no one reaches 300 points, the highest score at 5:00 wins | **PROPOSED — AWAITING USER APPROVAL** |

**Human players: minimum 4, recommended 6, maximum 8** — **PROPOSED — AWAITING USER APPROVAL**. This is one of the five baseline rules. A match needs at least 4 humans (fewer, and there is no one to hunt); it is designed around 6 (the recommended count, with 30 NPCs); it caps at 8 (more, and the rooftop is crowded and the 5:00 match becomes a shooting gallery). The NPC count scales with the human count so the puzzle density stays roughly constant (see §G.1).

**Match duration: 5:00 timer** — **PROPOSED — AWAITING USER APPROVAL**. This is one of the five baseline rules. Five minutes is long enough for observation, several flights, and 3–5 shots per player (at an 8 s cooldown, a player *could* fire ~37 times in 5:00, but the identification game means they will fire far fewer), and short enough for a mobile session — a match fits in a break, and a loss does not cost half an hour. The timer is shown on the HUD throughout (Section J) and counts down from 5:00.

**Win: first to 300 points, or highest score when the timer ends** — **PROPOSED — AWAITING USER APPROVAL**. A player who reaches 300 points wins immediately — the match ends at that moment, even if time remains. Three correct eliminations in a row (100 + 125 + 150 = 375) already exceed 300, so an early win is achievable but requires a streak — a single correct elimination never wins a match on its own. If no one reaches 300, the highest score at 5:00 wins. The 300-point threshold and the 5:00 timer are paired: the threshold is reachable, but not trivially, in five minutes.

**Ranking 1st–8th by score** — **PROPOSED — AWAITING USER APPROVAL**. All human players are ranked by match score, descending, from 1st to last (4th–8th depending on lobby size). NPCs are not ranked. A player marked "Left" (§C.7) keeps their score but cannot be ranked 1st, even if their score is highest. The results screen shows the full ranking with scores, correct/wrong counts, accuracy, and best streak (§H.2).

**Tie-break: most correct, fewest wrong, earliest last correct** — **PROPOSED — AWAITING USER APPROVAL**, in that order. If two or more players finish on the same score, the tie is broken by (1) most correct eliminations, then (2) fewest wrong eliminations, then (3) earliest last correct elimination (the player whose most recent correct elimination happened earliest wins — i.e. the player who reached the tied score first). If all three are still tied (identical correct, wrong, and last-correct time — vanishingly unlikely, but possible in a 4-player match with no eliminations), the tied players share the rank and the next rank is skipped (e.g. two players tied 1st, the next player is 3rd). There is no overtime in the MVP.

### H.4 XP and progression

| Rule | Value | Status |
|---|---|---|
| XP earned per match | XP = match score (positive score only; a negative match score earns 0 XP, never negative XP) | **PROPOSED — AWAITING USER APPROVAL** |
| XP per level | 100 XP per level (Level 1 → 2 needs 100 XP; every level needs 100 XP — flat, not increasing) | **PROPOSED — AWAITING USER APPROVAL** |
| What levels unlock | Cosmetics only (see §H.5) — never gameplay advantages | **PROPOSED — AWAITING USER APPROVAL** |
| Level cap | No cap in the design (levels continue indefinitely) | **PROPOSED — AWAITING USER APPROVAL** |
| XP persistence | XP persists across matches (account-level, server-stored — Phase 2/6) | **PROPOSED — AWAITING USER APPROVAL** |
| Match score vs. XP | Match score resets every match; XP accumulates | **PROPOSED — AWAITING USER APPROVAL** |

**XP = score (100 XP per level)** — **PROPOSED — AWAITING USER APPROVAL** for both rules. After each match, the player earns XP equal to their match score (if the match score is negative, they earn 0 XP — XP never goes negative). Every 100 XP is one level, flat: Level 1 → 2 needs 100 XP, Level 2 → 3 needs another 100 XP, and so on. A player who scores +275 in a match (the worked example in §H.1) earns 275 XP — two full levels and 75 XP toward the third. A player who scores +100 earns exactly one level. The flat 100 XP per level is deliberate: it is easy to understand ("every 100 points is a level") and it makes the first few levels arrive quickly, which is the retention hook for a new player.

**Levels unlock cosmetics only, no gameplay advantage** — **PROPOSED — AWAITING USER APPROVAL**. This is a hard rule, not a tuning choice: no level, cosmetic, or purchase in this game may change movement speed, range, cooldown, accuracy, stamina, or score. A Level 20 player and a Level 1 player have identical pigeons in every mechanical respect. The only difference is what they look like. This is what "no pay-to-win" means in this design, and it applies to progression as well as to purchases (see §H.5 and Section M in the full GDD).

### H.5 Unlockable cosmetics

| Cosmetic | What it is | Availability | Status |
|---|---|---|---|
| Feather tints (starter set) | 3 starter tints: Grey-blue (default), Warm brown, Pale cream | MVP — available from Level 1 (Grey-blue is default; Warm brown at Level 2; Pale cream at Level 3) | **PROPOSED — AWAITING USER APPROVAL** |
| Feather tints (further) | Additional tints (e.g. speckled, dark slate, warm tan) | Post-MVP — unlocked by level | **PROPOSED — AWAITING USER APPROVAL** |
| Hats | Small hats (e.g. cap, beanie, tiny crown) — purely visual, pigeon-sized | Post-MVP — unlocked by level or event | **PROPOSED — AWAITING USER APPROVAL** |
| Trails | Feather-trail effect when flying (faint, short-lived) | Post-MVP — unlocked by level or event | **PROPOSED — AWAITING USER APPROVAL** |
| Scope / Seedshot skins | Visual skins for the Seedshot and the scope vignette | Post-MVP — unlocked by level or event | **PROPOSED — AWAITING USER APPROVAL** |
| Any gameplay-affecting item | None — no item may affect speed, range, cooldown, accuracy, stamina, or score | Never — prohibited by design | **PROPOSED — AWAITING USER APPROVAL** |

**Cosmetics only, no pay-to-win** — **PROPOSED — AWAITING USER APPROVAL**. All cosmetics in this game are visual only. Feather tints change the pigeon's feather colour; hats sit on its head; trails leave a faint effect in flight; skins change the look of the Seedshot. None changes any number in §§E–H. A tint that made a pigeon harder to see (e.g. a rooftop-grey tint that blends into the roof) would be a gameplay advantage and is therefore *not* allowed as a cosmetic: tints are chosen so that every tint is equally visible at gameplay distance, and the art direction (Section K) must verify that before any tint ships — Pale cream is the riskiest tint on pale rooftops and must pass that test or be replaced.

**MVP has 3 starter tints, rest post-MVP** — **PROPOSED — AWAITING USER APPROVAL**. The MVP ships with exactly three feather tints: Grey-blue (default, Level 1), Warm brown (Level 2), and Pale cream (Level 3). That is the complete MVP cosmetic set — enough to prove the unlock flow works, small enough not to distract from the core loop. Every other cosmetic (further tints, hats, trails, skins) is post-MVP. Monetisation of cosmetics (whether they are earned by level, bought, or both) is Section M in the full GDD and is not decided here.

### H.6 Retention

| Retention feature | What it is | Availability | Status |
|---|---|---|---|
| Level-up unlocks (§H.4–§H.5) | Every 100 XP is a level; every level can unlock a cosmetic | MVP (3 starter tints) / Post-MVP (rest) | **PROPOSED — AWAITING USER APPROVAL** |
| Daily first-win bonus | +50 XP for the first match win of the day | Post-MVP only | **PROPOSED — AWAITING USER APPROVAL** |
| Weekly challenges | Weekly challenges (e.g. "Eliminate 5 humans in a week", "Win 3 matches") with XP rewards | Post-MVP only | **PROPOSED — AWAITING USER APPROVAL** |
| Results screen + accuracy | Every match ends with a results screen showing rank, score, accuracy, and best streak — the player can see improvement match to match | MVP | **PROPOSED — AWAITING USER APPROVAL** |
| Daily login reward | None in MVP; not designed here | Post-MVP — undecided | **PROPOSED — AWAITING USER APPROVAL** |

**Daily first-win bonus +50 XP (post-MVP)** — **PROPOSED — AWAITING USER APPROVAL**. After the MVP, the first match win of each day awards +50 XP on top of the match-score XP. It is post-MVP because it needs a daily-reset system (server-side, Phase 2/6) that the MVP does not need. It is a retention hook, not a gameplay rule: it does not change any match, only the XP earned after it.

**Weekly challenges (post-MVP)** — **PROPOSED — AWAITING USER APPROVAL**. Weekly challenges (for example "Eliminate 5 humans in a week" or "Win 3 matches") with XP rewards are a post-MVP retention feature. The exact challenge list, XP values, and rotation are not designed here — they are for the live-operations design (Section M) after the MVP is proven.

**What retention is *not* in the MVP.** There is no daily login reward, no battle pass, and no streak-of-days system in the MVP. The MVP retention loop is deliberately minimal: play a match, see your rank and accuracy, earn XP, level up, unlock a tint, play again. If that loop does not retain players, no daily bonus will save it — and if it does, the post-MVP features above can be added on top.

### H.7 MVP vs. post-launch — summary for this section

Every table in §H carries its own MVP / post-MVP column. The summary below repeats it in one place so the MVP scope (Section N / `MVP-Scope.md`) can be checked against it.

| Feature | MVP | Post-MVP |
|---|---|---|
| Correct +100, wrong −50 | Yes — **PROPOSED — AWAITING USER APPROVAL** | — |
| Streak +25 stacking | Yes — **PROPOSED — AWAITING USER APPROVAL** | — |
| Assist +25 | No | Yes — **PROPOSED — AWAITING USER APPROVAL** |
| Win bonus +50 | No | Yes — **PROPOSED — AWAITING USER APPROVAL** |
| Accuracy % shown, no points | Yes — **PROPOSED — AWAITING USER APPROVAL** | — |
| Ranking 1st–8th, tie-break as in §H.3 | Yes — **PROPOSED — AWAITING USER APPROVAL** | — |
| XP = score, 100 XP per level, cosmetics only | Yes — **PROPOSED — AWAITING USER APPROVAL** | — |
| 3 starter feather tints | Yes — **PROPOSED — AWAITING USER APPROVAL** | — |
| Further tints, hats, trails, skins | No | Yes — **PROPOSED — AWAITING USER APPROVAL** |
| Daily first-win bonus +50 XP | No | Yes — **PROPOSED — AWAITING USER APPROVAL** |
| Weekly challenges | No | Yes — **PROPOSED — AWAITING USER APPROVAL** |
| Difficulty setting (Easy/Hard NPCs) | No (one difficulty) | Possible — undecided, not designed here |

---

## Cross-checks for this draft

- **Canonical numbers are used exactly and consistently.** Human counts 4 / 6 / 8 with NPCs 24 / 30 / 36; match 5:00, win at 300 or highest at timer, tie-break most correct → fewest wrong → earliest last correct; correct +100, wrong −50, streak +25 stacking, no assist in MVP; Seedshot 1 shot per 8 s, range 30 m, zoom 2.5×, scope-in 0.6 s, no ammo; walk 2.2 m/s, scurry 3.8 m/s, flight 7 m/s, stamina 6 s, recharge 4 s, takeoff 1 s run-up or instant from perch, hold Fly to flap / release Fly to glide (stamina empty → glide automatically), automatic landing; respawn 5 s, random spawn, 3 s grace. Revision 2 (25 Dec 2026) corrected further contradictions across §§C–O — see the reconciliation log at the top of this document.
- **Seedshot is defined completely in one place (§F.2)** — concept/fiction, controls (hold Aim to scope, tap Fire), range 30 m, cooldown 8 s, accuracy (hipfire 8° / scoped 1.5°), scope behaviour (2.5×, 0.6 s, 1.0 m/s while scoped, sway steadying after 1 s still), hit detection, elimination feedback, wrong-target feedback and penalty, limitations (no shot beyond 30 m, no ammo, cooldown prevents spam, scope glint, no aim assist in MVP), and balance implications. Other sections use the same Seedshot numbers.
- **The five baseline rules are proposals only.** 4–8 human players; 5-minute matches; +100 correct elimination; −50 NPC/innocent elimination; Seedshot as the MVP elimination tool — each is labelled **PROPOSED — AWAITING USER APPROVAL** on first use and in every table/summary where it appears. None is presented as approved, decided, or confirmed.
- **Approved decisions are preserved.** Every human controls a pigeon; NPC pigeons coexist; identify and eliminate human pigeons; correct = positive points; NPC = penalty; third-person movement + first-person/scope aiming; greybox first. No approved decision was changed.
- **No Phase 2 decision is made.** No engine, backend, server architecture, or hosting provider is selected. Hit detection is specified at design level (server-authoritative raycast) without selecting the networking architecture.
- **Animation states:** 16 states listed in §E.7 (12 required minimum exceeded: idle, walk, scurry, turn, peck, takeoff, flap, glide, land, perch idle, hit, eliminated, plus drink, scatter, scope/aim, rest).
- **Open questions carried forward (not decided here):** exact capsule size and perch-point placement (Phase 3 greybox tuning); exact HUD layout (Section J); final NPC timer values within the stated bands (Phase 5 tuning); whether any aim assist is needed (Phase 10 tuning question); weekly-challenge list and XP values (post-MVP live-operations design).

---

*End of GDD Part 2 draft (Sections E–H). To be merged into GDD-v1.0.md with Parts 1 and 3. No installation, download, game project, gameplay code, or Phase 2 work was done for this draft.*

---

## I. Maps and environments

### I.1 MVP map concept — "Rooftop Row"

**Map name "Rooftop Row" — PROPOSED — AWAITING USER APPROVAL.** The MVP map is a single original urban rooftop-and-street block, designed to be built first as a greybox and to teach the core loop in one readable space. It is **not** a copy of any location, map, or layout from the reference video or from *Pigeon Agents*; the reference video is inspiration for the general rooftop-pigeon experience only. The map's job is to make the identification game work: enough pigeons in view to hide among, enough cover to move unseen, and no place from which one player can dominate the whole map.

| Property | Specification |
|---|---|
| Name | "Rooftop Row" — PROPOSED — AWAITING USER APPROVAL |
| Setting | Original urban block: three adjacent low-rise buildings and the street between them, late-afternoon daylight |
| Footprint | 70m × 50m — PROPOSED — AWAITING USER APPROVAL |
| Vertical structure | 3 rooftops at different heights + street level — PROPOSED — AWAITING USER APPROVAL. Heights (proposed): Roof A 6m, Roof B 9m, Roof C 12m above street level — PROPOSED — AWAITING USER APPROVAL. Height differences create sightline breaks and perching tiers without creating a single dominant sniper roof |
| Spawn points | 8 spawn points — PROPOSED — AWAITING USER APPROVAL: 3 on street level, 2 on Roof A, 2 on Roof B, 1 on Roof C. No spawn point has a direct line of sight to another spawn point at match start |
| Water points | 3 water points — PROPOSED — AWAITING USER APPROVAL: Roof A tank drip, street-level puddle, Roof B ledge drip. A player within 1.5m of a water point sees a context DRINK button (§J.5); NPCs drink at water points (§G.3) |
| Seed-pile flock zones | 4 seed-pile flock zones — PROPOSED — AWAITING USER APPROVAL (see §I.4) |
| Perch points | 12+ perch points — PROPOSED — AWAITING USER APPROVAL (see §I.5) |
| Human players | 4–8 — PROPOSED — AWAITING USER APPROVAL (min 4, recommended 6, max 8 — PROPOSED — AWAITING USER APPROVAL) |
| NPC pigeons | 24 / 30 / 36 — PROPOSED — AWAITING USER APPROVAL (24 at 4 humans, 30 at 6 humans, 36 at 8 humans — PROPOSED — AWAITING USER APPROVAL), so the human-to-bird ratio is 1 in 7 at 4 humans, 1 in 6 at 6 humans, and 1 in 5.5 at 8 humans — close, but not constant (see §C.1) |
| Match duration on this map | 5:00 — PROPOSED — AWAITING USER APPROVAL |

### I.2 Gameplay requirements the map must satisfy

The map is judged against these requirements, in priority order. A greybox that fails requirement 1 or 2 is not ready for playtesting, however pretty it looks.

1. **Identification must be possible and non-trivial.** At any moment, a player standing in a flock zone should see at least 4–6 pigeons at once, so a human can hide, and a careful observer can compare behaviour. Conversely, no single vantage point may show the whole map or more than roughly a third of its pigeons at once.
2. **Movement must be a choice, not a corridor.** Every flock zone must be reachable by at least two routes (ground and rooftop, or rooftop and flight), so a player is never forced down one predictable path.
3. **Aiming must be a commitment.** Entering scope view narrows vision and slows the player to 1.0 m/s (see Part 2, §F), so the map must give scoped players cover nearby and give their targets a chance to break line of sight.
4. **NPCs must be able to navigate it.** Every seed pile, perch, and walkway the design relies on must be reachable by NPC ground movement or short NPC flights, with no NPC trap points (see §I.7).
5. **Performance on the target device must be achievable.** The map is small, low-poly, and modular by design (see §I.8). The target test device is the iPhone 12 Pro (Phase 0). No Phase 2 engine decision is made here; the design requirement is that the map's draw-call, polygon, and texture budgets must be set in Phase 2 and the map must fit them.

### I.3 Rooftops, streets, and buildings

The map is three buildings in a row along a short street, with a narrow alley behind them. Each building is a simple block with a flat roof, a parapet, rooftop props, and one access route from the street.

| Area | Height above street | Contents and gameplay role |
|---|---|---|
| Street level | 0m | The main ground plane: pavement, a road strip, planters, a parked cart, bins, and two seed piles. The widest sightlines on the map are here, and the most NPC foot traffic. A player crossing the street is visible; a player hugging the building line is not |
| Roof A (west) | 6m — PROPOSED — AWAITING USER APPROVAL | Lowest roof; easiest to reach by flight and by a fire-escape stair prop. Two water tanks and a vent block sightlines across it. Two spawn points and one seed pile |
| Roof B (centre) | 9m — PROPOSED — AWAITING USER APPROVAL | Middle roof; the map's central landmark, with an air-conditioning cluster and a clothesline. One spawn point, one seed pile, and the best mid-height perches |
| Roof C (east) | 12m — PROPOSED — AWAITING USER APPROVAL | Highest roof; the only place with a view across all three roofs, but its sightlines to the street are broken by the parapet and by Roof B. One spawn point, no seed pile — a lookout roof, not a feeding roof |
| Alley (behind) | 0m | Narrow ground lane behind the buildings, with bins and a drainpipe. A quiet rotation route with short sightlines and one perch line. No seed pile, so fewer NPCs — a player lingering here is itself a clue |

**Buildings as cover, not decoration.** Every rooftop prop (water tank, AC unit, vent, chimney, clothesline post) is placed to break a sightline, not to fill space. Props are low-poly boxes and cylinders in the greybox; their final art is a Phase 7 matter. Rooftop edges have parapets 1.0m high (proposed — PROPOSED — AWAITING USER APPROVAL) that block ground-level sightlines from below while still allowing a perched pigeon to see over them.

### I.4 Cover and sightlines

**Sightline rule — PROPOSED — AWAITING USER APPROVAL: no sightline on the map is longer than 30m.** This matches the Seedshot range of 30m — PROPOSED — AWAITING USER APPROVAL — so that the Seedshot range — PROPOSED — AWAITING USER APPROVAL — is the map's maximum engagement distance, not a smaller number imposed by the map. A player can never be eliminated from further away than the tool's own range, and a player at maximum range is always at the edge of scope readability. Sightlines are measured in the greybox with a straight-line test from every perch and spawn point; any sightline over 30m must be broken by a prop, a parapet, or a height change before the map is accepted.

**Cover rule — PROPOSED — AWAITING USER APPROVAL: hard cover is available every 8–10m along every movement route.** "Hard cover" means a prop or parapet tall enough to hide a pigeon (at least 0.5m above the walking surface) and wide enough to hide behind while walking. Cover spacing is checked per route: street centre line, both pavement lines, each roof's crossing line, and the alley. If a stretch longer than 10m has no cover, a prop must be added or the route re-laid. Cover does not block movement — it blocks sight. A player behind cover can still be heard (see §K.4) and can still be seen if they move out.

**Sightline types on the map (by design):**

| Sightline type | Where | Design intent |
|---|---|---|
| Short (under 10m) | Inside flock zones, alley, around rooftop props | Close observation; the player must watch behaviour, not just shapes |
| Medium (10–20m) | Street crossings, roof-to-roof gaps, roof-to-street | The main engagement band; scope view (2.5x — PROPOSED — AWAITING USER APPROVAL) is useful but not required |
| Long (20–30m) | Roof C to Roof A across Roof B; street end to end | Maximum-range shots only; target is small, identification is hard, and the shooter is exposed while scoped |

**No sightline may cross a spawn point.** A freshly spawned player (in 3s spawn grace — PROPOSED — AWAITING USER APPROVAL) must not be visible from any perch or rooftop edge at the moment of spawning. This is checked in the greybox before any playtest.

### I.5 Perches

**12+ perch points — PROPOSED — AWAITING USER APPROVAL.** Perches are the map's observation posts and resting points. A perch is a narrow horizontal surface (wire, pipe, ledge, railing, AC-unit edge) at least 0.3m long, at a height where a perched pigeon can see a flock zone but cannot see the whole map.

| Perch group | Count (proposed) | Location | Notes |
|---|---|---|---|
| Street wires | 4 — PROPOSED — AWAITING USER APPROVAL | Two wires crossing the street at 4m and 5m height | See both pavements; exposed — a pigeon sitting here for long is suspicious |
| Roof parapets | 4 — PROPOSED — AWAITING USER APPROVAL | Roof A (2), Roof B (1), Roof C (1) | See the roof below or the street; the classic lookout |
| Pipes and ledges | 3 — PROPOSED — AWAITING USER APPROVAL | Alley drainpipe, Roof B ledge, street shop awning edge | See one flock zone each; sheltered, good for hiding |
| AC / tank tops | 2 — PROPOSED — AWAITING USER APPROVAL | Roof B AC cluster, Roof A water tank | Highest perches on their roofs; see far but are silhouetted against the sky |

Perching is a movement state (see Part 2, §E), not a safe zone: a perched pigeon can still be eliminated, and a pigeon that perches in the same spot for a whole match is giving observers a pattern to read. NPCs use perches too, on their own rotation, so "on a perch" alone is never proof of a human.

### I.6 Movement routes — ground, rooftop, and flight

Three route families connect the map's four flock zones. Every zone is reachable by at least two families.

| Route family | Paths | Rules |
|---|---|---|
| Ground routes | Street pavement (both sides), street centre, alley | Walk 2.2 m/s, run 3.8 m/s — PROPOSED — AWAITING USER APPROVAL. Ground routes pass all four seed piles. The street centre is fastest and most exposed; the pavements and alley are slower and covered |
| Rooftop routes | Roof A ↔ Roof B ↔ Roof C via gaps and a plank bridge (A–B) and a pipe crossing (B–C) | Rooftop gaps are 2–3m wide: walkable by a running pigeon on the plank/pipe, or crossable by a short flight. A pigeon crossing a gap is visible and cannot shoot mid-crossing |
| Flight lanes | Three lanes: street lane (low, 4–6m), roof lane (8–12m), alley lane (low, 3–5m) | Flight speed 7 m/s, stamina 6s — PROPOSED — AWAITING USER APPROVAL. A full 6s flight crosses the map once. Flight is fast, loud (wing-flap audio, §K), and visible — it is an escape and rotation tool, not a stealth tool. Landing is required before aiming; a pigeon cannot fire the Seedshot (PROPOSED — AWAITING USER APPROVAL) while airborne |

**Route design rule — PROPOSED — AWAITING USER APPROVAL: no route is the only way to a flock zone, and no flock zone is reachable only by flight.** A player who has spent their flight stamina must still be able to walk to every zone. Flight stamina (6s — PROPOSED — AWAITING USER APPROVAL) regenerates only while grounded or perched, not while flying.

### I.7 NPC activity zones — the 4 seed piles

**4 seed-pile flock zones — PROPOSED — AWAITING USER APPROVAL.** Seed piles are where NPC pigeons gather, feed, and mill about. They are the heart of the identification game: a human who wants to hide goes to a seed pile; a hunter who wants to find humans watches seed piles.

| Zone | Location | NPC allocation (at 30 NPCs) | Character |
|---|---|---|---|
| Seed Pile 1 — Street West | Street level, west pavement | 10 NPCs — PROPOSED — AWAITING USER APPROVAL | The biggest flock; the noisiest, busiest zone. Best hiding, hardest observation |
| Seed Pile 2 — Street East | Street level, east pavement near the cart | 8 NPCs — PROPOSED — AWAITING USER APPROVAL | Mid-size flock; the cart gives cover at its edge |
| Seed Pile 3 — Roof A | Roof A, beside the water tanks | 7 NPCs — PROPOSED — AWAITING USER APPROVAL | Rooftop flock; fewer birds, better sightlines for the observer |
| Seed Pile 4 — Roof B | Roof B, by the AC cluster | 5 NPCs — PROPOSED — AWAITING USER APPROVAL | Smallest flock; a human here stands out more, but the perches above are excellent |

NPC allocation scales with the NPC total (24 / 30 / 36 — PROPOSED — AWAITING USER APPROVAL): at 24 NPCs the piles hold roughly 8/6/6/4; at 30 NPCs roughly 10/8/7/5; at 36 NPCs roughly 12/10/8/6 — PROPOSED — AWAITING USER APPROVAL. NPCs drift between piles over the course of a match (see Part 2, §G), so no pile's headcount is fixed. A pile with zero NPCs is a design failure for that moment — the NPC system must keep at least 2 NPCs at each pile at all times in the MVP (kept by the NPC replacement rule, §G.8) (proposed — PROPOSED — AWAITING USER APPROVAL).

### I.8 Map boundaries

**Boundary rule — PROPOSED — AWAITING USER APPROVAL: invisible walls + visual parapets; falling off the map triggers an auto-glide back; no fall damage in the MVP.**

- **Ground boundary:** the street and alley are enclosed by building faces, fences, and a low wall at each end. The playable edge is visible (a wall, a shutter, a fence) and matches the invisible collision wall exactly — a player never bumps into empty air at ground level.
- **Rooftop boundary:** every roof edge has a parapet. The parapet is visual (the player sees why they cannot walk off) and the invisible wall sits at the parapet's outer face. A player who walks into the parapet stops; they do not fall.
- **Falling off:** because roofs are enclosed, falling off happens only if a player flies beyond the map edge or is knocked off a gap crossing. In that case, the pigeon auto-glides back to the nearest safe landing point (proposed — PROPOSED — AWAITING USER APPROVAL) — a short, automatic, non-steerable glide of at most 3s that returns the pigeon to the roof or street it came from. The player cannot shoot during the auto-glide. This auto-glide is a separate recovery state from the player's glide (§E.3, transition 10): the player's glide is entered by releasing the Fly button (or by stamina emptying) and is steerable; the auto-glide cannot be steered and ends only by landing at the nearest safe point.
- **No fall damage in the MVP — PROPOSED — AWAITING USER APPROVAL.** Falling is a positioning setback (time lost, exposure), not a health/score penalty. Fall damage is a post-MVP design question, not an MVP rule.
- **Out-of-bounds in flight:** flying beyond the map's horizontal boundary triggers the same auto-glide back (non-steerable recovery state, §E.3 transition 10). There is no way to leave the map or to get stuck outside it in the MVP.

### I.9 Readability and performance budget (design requirements for Phase 2)

These are design requirements, not engine choices. Phase 2 must set the numeric budgets; the map must fit them.

- **Pigeon readability:** a pigeon at 30m (maximum Seedshot range — PROPOSED — AWAITING USER APPROVAL) must be at least 12 pixels tall (PROPOSED — AWAITING USER APPROVAL) on an iPhone 12 Pro screen in scope view, and distinguishable from the background by silhouette and colour contrast, not by a label or outline that reveals whether it is human.
- **Background restraint:** the map's background (sky, distant buildings) is flat, pale, and low-detail by design, so pigeons — dark grey bodies against pale surfaces — read instantly. No busy textures behind flock zones.
- **Prop budget (design intent):** the greybox uses fewer than 40 distinct prop shapes and fewer than 200 total prop instances (both PROPOSED — AWAITING USER APPROVAL); the final art pass (Phase 7) must not exceed the budget Phase 2 sets.
- **Flock readability:** NPCs in a flock zone must not overlap so densely that individual birds cannot be counted. The design cap is 14 pigeons in any 5m-radius circle (proposed — PROPOSED — AWAITING USER APPROVAL); the NPC system must spread birds that exceed it.

### I.10 Future environment families (post-MVP only)

Each family below is a **post-MVP possibility, not an MVP requirement**. None is approved as a map specification. Each is one paragraph, with one gameplay twist that would make it play differently from "Rooftop Row" rather than merely look different.

**Forest — post-MVP only.** A woodland clearing with tall trees, fallen logs, a stream edge, and dappled light. The gameplay twist is **vertical cover from above**: dense canopy breaks long sightlines from perches and flight, so observation happens mostly at ground level among roots and logs, and flight is a short, risky hop between clearings rather than a map-crossing rotation. A forest map would need new NPC behaviour (ground-foraging flocks that rarely perch high) and new audio (wind in leaves, stream), and it would test whether the identification game still works when the sky is taken away.

**Desert — post-MVP only.** A sun-bleached settlement edge: flat-roofed mud-brick buildings, a well, market stalls, and open sand between them. The gameplay twist is **heat-haze and long, cover-poor sightlines**: the map would deliberately break the 30m sightline rule with a few 40m+ sightlines across open sand, compensated by a shimmer effect that makes distant identification unreliable and by midday shadows that move as the match progresses. A desert map would need a new readability solution (pale birds on pale sand) and a reason to cross open ground (a single central water source that draws flocks).

**Island / coastal — post-MVP only.** A harbour edge: a pier, fishing boats, a lighthouse base, cliffs, and a beach. The gameplay twist is **wind**: a steady sea wind that pushes flying pigeons sideways and makes long flights drift, so flight routes must be planned against the wind and a pigeon that flies upwind arrives slower and louder. A coastal map would need wind-readable feedback (flags, spray, gull audio) and NPC behaviour that shelters from the wind, and it would test whether a moving environmental force adds fair depth or unfair randomness.

---

## J. UI/UX and iPhone controls

### J.1 Design principles (touch-first)

**Project premise:** iPhone-first, touch controls. No keyboard/mouse as primary input. Every control in this section is designed for two thumbs on a phone held in landscape. Matches are landscape-only: the orientation locks when a match starts, and rotating the phone mid-match does nothing. Menus work in portrait or landscape (§J.2). and every screen must work inside the iPhone safe area (notch / Dynamic Island, home indicator, rounded corners). The test device is the iPhone 12 Pro (Phase 0); the design must also be checked on smaller and larger iPhones in Phase 10.

1. **Left thumb moves, right thumb looks and acts.** No control requires a third finger in normal play. All essential actions are reachable without shifting grip.
2. **Buttons are big and forgiving.** Minimum touch target 44×44 points (proposed — PROPOSED — AWAITING USER APPROVAL), following the platform convention; the Aim and Seedshot buttons are larger (64 points minimum — PROPOSED — AWAITING USER APPROVAL).
3. **Information is glanceable.** Score, timer, and cooldown must be readable in under half a second while moving. Numbers are large; text labels are short.
4. **No information the player should not have.** The HUD never labels a pigeon as human or NPC, never shows a health bar over another pigeon, and never shows another player's score in a way that identifies them (see §L.4).
5. **Every screen works one-handed in menus, two-handed in matches.** Menus (main menu, lobby, results, settings) are usable with one thumb; the match itself assumes two thumbs.

### J.2 Main menu

| Element | Specification |
|---|---|
| Layout | Portrait-friendly menu over a slow, ambient background scene (pigeons on a rooftop, no gameplay). Title, working title to be chosen in Part 1 (§A) — **not** decided here |
| Buttons (top to bottom) | Play (large, primary), How to Play, Customise (tints — see §M), Settings, Profile / Stats |
| Play flow | One tap on Play goes to matchmaking (see §J.3). No mode select in the MVP — there is one mode: the 5:00 match — PROPOSED — AWAITING USER APPROVAL |
| How to Play | Three short screens: (1) "Blend in. Watch the flock." (2) "Spot the human. Don't shoot the innocent." (3) "Seedshot: one tool, 8s cooldown — PROPOSED — AWAITING USER APPROVAL." Each screen has one illustration and at most two sentences |
| Profile / Stats | Matches played, correct eliminations, wrong eliminations, accuracy, best score, current XP and level. All stored locally in the MVP; server-stored progression is a Phase 2/6 matter |
| Version and feedback | Small version string and a feedback button (post-MVP: links to TestFlight feedback; in the MVP it opens a plain in-app form or mail link — to be decided in Phase 2) |

### J.3 Matchmaking and lobby

**Lobby design — PROPOSED — AWAITING USER APPROVAL (whole subsection).** The MVP lobby is deliberately simple: it presents the §C.2 flow (queue → 30s countdown → match or cancel) and nothing else. There is no Ready button, no 60-second queue, and no 3-2-1 countdown. Parties, friends lists, private lobbies, and ranked queues are post-MVP.

| Step | Behaviour |
|---|---|
| Queue | Player taps Play, enters a queue. The queue fills a match of 4–8 human players — PROPOSED — AWAITING USER APPROVAL (min 4, recommended 6, max 8 — PROPOSED — AWAITING USER APPROVAL). There is no skill-based matchmaking in the MVP — with a small early player base, strict skill matching would mean long waits for everyone. Players are matched first-come, first-served, up to 8 |
| Lobby screen | Player slots shown as pigeon silhouettes (not names or avatars that could identify play style). The player's own slot is marked "You". A 30-second countdown runs from the first player joining (§C.2). The lobby shows the current player count (e.g. "5/8 players"), the countdown, and a rotating tip. Players can leave the lobby freely before the match starts; leaving does not cost anything. There is no "Ready" toggle and no host; the server starts the match |
| Extension / cancel | If the 30-second timer expires with fewer than 4 humans, the lobby extends once by a further 30 seconds (PROPOSED — AWAITING USER APPROVAL). If it still has fewer than 4 after the extension, the lobby cancels and players are returned to the menu with a "Not enough players — try again" message (PROPOSED — AWAITING USER APPROVAL) |
| Map and mode display | Lobby shows the map name "Rooftop Row" — PROPOSED — AWAITING USER APPROVAL — and the match rules summary: "5:00 — PROPOSED — AWAITING USER APPROVAL. First to 300 or highest at the timer — PROPOSED — AWAITING USER APPROVAL. Correct +100, wrong −50 — PROPOSED — AWAITING USER APPROVAL." (Each of those three numbers is PROPOSED — AWAITING USER APPROVAL, as stated in the header.) |
| Loading | Loading screen shows the map name, three tips, and a progress indicator. No player names are shown before spawn, so no one can pre-target a player |
| Spawn | Players spawn simultaneously at 8 spawn points (see §I.1) for the 15-second spawn/intro period (§C.3). Spawn grace is 3s — PROPOSED — AWAITING USER APPROVAL (see §C.4). There is no 3-2-1 countdown — the 15s intro is the spawn period |
| Disconnect in lobby | A player who disconnects before the match starts is removed from the lobby; the countdown continues with the remaining players and the §C.2 extension/cancel rule applies. If the match has already started, §C.7 applies |


### J.4 HUD (in-match)

**HUD layout — PROPOSED — AWAITING USER APPROVAL (whole subsection).** All HUD elements sit inside the safe area. The layout below is for landscape play on iPhone.

| Element | Position | Specification |
|---|---|---|
| Score (own) | Top-centre | Large number, own score only. Label "YOU" above it in small caps. No other player's live score is shown (see §L.4). On a correct elimination the number pulses and "+100" — PROPOSED — AWAITING USER APPROVAL — floats up; on a wrong elimination "−50" — PROPOSED — AWAITING USER APPROVAL — floats up in the penalty colour (see §J.7) |
| Match timer | Top-right | "5:00" counting down — PROPOSED — AWAITING USER APPROVAL (the 5:00 match duration is PROPOSED — AWAITING USER APPROVAL). Turns amber under 60s and red under 30s (proposed — PROPOSED — AWAITING USER APPROVAL). At 0:00 the match ends (see Part 2, §C) |
| Target indicator | Top-left | Small text: "First to 300" — PROPOSED — AWAITING USER APPROVAL — with the current leader's score shown as a number only (no name), so the player knows how far behind or ahead they are without knowing who leads |
| Cooldown radial | Around the Aim / Seedshot button (bottom-right) | A circular sweep showing the Seedshot cooldown: 8s — PROPOSED — AWAITING USER APPROVAL. Full and bright = ready; sweeping and dimmed = cooling down, with the remaining seconds shown as a number inside the radial |
| Streak indicator | Below own score | Small dots or a "×2, ×3…" badge showing the current correct-elimination streak. The streak bonus is +25 per consecutive correct elimination after the first — PROPOSED — AWAITING USER APPROVAL |
| Movement joystick | Bottom-left | Left virtual joystick (see §J.5) |
| Aim button | Bottom-right, above the Seedshot button | Hold to enter scope view; release to exit. Labelled "AIM" with a scope icon |
| Seedshot button | Bottom-right, below Aim | Tap to fire the Seedshot — PROPOSED — AWAITING USER APPROVAL — hipfire (8° spread) or scoped (1.5° spread) when the cooldown is ready. Greyed out with the radial sweep while cooling down (8s — PROPOSED — AWAITING USER APPROVAL) |
| Fly button | Right edge, mid-height | Dedicated Fly button (see §J.5) |
| Peck button (context) | Centre-right, appears only near seeds | Context "PECK" button (see §J.5) |
| Drink button (context) | Centre-right, appears only near water points | Context "DRINK" button (see §J.5) |
| Listen button | Left edge, above the joystick | Hold-to-use "LISTEN" button (see §J.5). Cooldown shown as a radial sweep around the button. **Online version only — the button does not appear in the prototype HUD** (§N.2 row 24) |
| Pause button | Top-left | Tap to open the pause / settings overlay (§J.8) |
| Minimap | — | **NO minimap in the MVP — stated explicitly.** The MVP has no minimap, no player dots, and no off-screen indicators except the Listen arc (§D.5). Observation must be done by looking, not by reading a map. A minimap is post-MVP (see §N) and, if added later, must be designed so it cannot reveal human identities (see §L.4) |
| Elimination feed | — | **No elimination feed in the MVP.** Eliminations are announced only to the shooter and the eliminated player (see §J.6), so other players cannot use a feed to track who is where |

### J.5 Movement, flight, aim, and interaction controls

**Movement controls — left virtual joystick — PROPOSED — AWAITING USER APPROVAL (whole subsection).** The joystick appears where the left thumb touches down in the bottom-left quadrant (floating joystick), not at a fixed spot, so different hand sizes and grips work. Pushing the stick moves the pigeon in that direction relative to the camera.

| Input | Action |
|---|---|
| Joystick, small deflection | Walk at up to 2.2 m/s — PROPOSED — AWAITING USER APPROVAL |
| Joystick, full deflection (to the edge) | Run at up to 3.8 m/s — PROPOSED — AWAITING USER APPROVAL. Running is louder and more visible (head-bob increases, see §K.2) than walking |
| Joystick, neutral | Pigeon stops and idles (head-bob idle, occasional peck if near seeds) |
| Joystick direction + camera drag | Movement is camera-relative; dragging the right side of the screen rotates the camera, and the joystick direction follows the new camera facing |

**Flight controls — PROPOSED — AWAITING USER APPROVAL (whole subsection).** One way to take off: the Fly button (proposed). There is no double-tap joystick takeoff in the MVP — the joystick's full deflection is run (§J.5, movement controls), so a double-tap gesture would conflict with running.

- **Dedicated Fly button — one button, one meaning per state (§E.3 state machine):** on the ground, press Fly after a 1 s run-up to take off (a press without the run-up does nothing, with a small "not ready" pulse; a press begun before the run-up completed does not auto-fire); on a perch, press Fly to take off instantly. While airborne, **hold** the Fly button to flap (powered flight, 7 m/s — PROPOSED — AWAITING USER APPROVAL, stamina 6 s — PROPOSED — AWAITING USER APPROVAL); **release** it to glide (unpowered, steerable, speed decays toward ~4 m/s). Pressing Fly again mid-glide resumes flapping if stamina remains. When stamina empties the pigeon glides automatically, whatever the button is doing, and holding with empty stamina has no effect. Holding the joystick while airborne steers in both powered flight and glide. Stamina recharges only while grounded or perched (4 s for a full recharge, no partial credit).
- **Landing:** the pigeon lands automatically when it reaches a landable surface within landing range and below a shallow descent angle — there is no Land button. Landing has a short recovery (0.5s, proposed — PROPOSED — AWAITING USER APPROVAL) during which the pigeon cannot shoot. A pigeon cannot fire the Seedshot — PROPOSED — AWAITING USER APPROVAL — while airborne, gliding, or auto-gliding. Leaving the map boundary triggers the auto-glide recovery (§I.8): automatic, non-steerable, max 3 s, no shooting — a separate state from the player's steerable glide.
- **Perching:** landing on a perch is automatic, like any landing (§E.3). Pressing the Fly button while perched takes off again — instantly, with no run-up.

**Aim / scope controls — PROPOSED — AWAITING USER APPROVAL (whole subsection).**

| Input | Action |
|---|---|
| Hold Aim button | Enter first-person/scope view at 2.5x magnification — PROPOSED — AWAITING USER APPROVAL (the 2.5x scope is PROPOSED — AWAITING USER APPROVAL). The pigeon moves at most 1.0 m/s (walk only); the joystick still works but is capped at 1.0 m/s (§F.2.4). Field of view narrows to a circular scope view with a darkened edge, as in the reference video's scope presentation (inspiration only — our scope UI is original) |
| Drag right side of screen (while scoped) | Look / aim. Drag speed is slowed while scoped (proposed sensitivity 50% of normal look — PROPOSED — AWAITING USER APPROVAL) so fine aiming is possible |
| Release Aim button | Exit scope view, return to third-person. There is a 0.3s re-entry delay (proposed — PROPOSED — AWAITING USER APPROVAL) before the player can scope again, to prevent scope flicker |
| Tap Seedshot button (hipfire or scoped, cooldown ready) | Fire the Seedshot — PROPOSED — AWAITING USER APPROVAL. Range 30m — PROPOSED — AWAITING USER APPROVAL. Cooldown 8s — PROPOSED — AWAITING USER APPROVAL — starts immediately on firing, whether the shot hits or misses |

**Interaction controls — context Peck button — PROPOSED — AWAITING USER APPROVAL.** When the player's pigeon is within 1.5m of a seed pile (proposed — PROPOSED — AWAITING USER APPROVAL), a "PECK" button appears centre-right. Tapping it makes the pigeon peck once (~0.5s per peck). Repeated taps chain into a peck bout of 2–6s containing 3–8 pecks — the same bout NPCs use (§G.3) — so a human can match the flock's rhythm. Pecking is the main blending action: it is how a human imitates NPC feeding behaviour (see Part 2, §D and §G). Pecking gives no points and has no cooldown; a player who never pecks near seeds is behaving unlike the flock, and a player who pecks constantly is also behaving unlike the flock (NPCs peck in bursts — see Part 2, §G).

**Interaction controls — context DRINK button — PROPOSED — AWAITING USER APPROVAL.** When the player's pigeon is within 1.5m of a water point (§I.1), a "DRINK" button appears centre-right. Tapping it plays a 2s head-dip (see §E.6). Drinking gives no points and has no cooldown.

**Interaction controls — LISTEN button — PROPOSED — AWAITING USER APPROVAL.** The "LISTEN" button sits on the left edge above the joystick. Hold it to listen (see §D.5): hold max 3s, 5s cooldown shown as a radial sweep around the button, ground/perched only. While listening the pigeon stands still, head tilted. **Online version only — there is no LISTEN button or Listen cue in the prototype** (§N.2 row 24).

**Rest is automatic, with no button** (see §E.5): after 3s with no movement input the pigeon sits; any movement input exits Rest immediately.

The MVP interaction buttons are Peck and Drink in the prototype, plus Listen in the online version only (row 24), plus Fly and Aim/Seedshot. Perching is by landing on a perch, not by a button.

### J.6 Elimination feedback, score display, and timer

| Event | Feedback (to the shooter) | Feedback (to the eliminated player) | Feedback (to everyone else) |
|---|---|---|---|
| Correct elimination (+100 — PROPOSED — AWAITING USER APPROVAL) | "+100" float, chime + thud (see §K.5), score pulses, streak badge updates. The eliminated pigeon puffs into feathers and falls | "You were spotted!" screen, 5s respawn countdown — PROPOSED — AWAITING USER APPROVAL (the 5s respawn is PROPOSED — AWAITING USER APPROVAL), then respawn at a random spawn point with 3s grace — PROPOSED — AWAITING USER APPROVAL | A distant feather puff and a soft thud if in earshot (spatial audio, §K.4). No name, no score change shown, no elimination feed |
| Wrong elimination (−50 — PROPOSED — AWAITING USER APPROVAL) | "−50" float in penalty colour, low buzz (see §K.5), score pulses red, and the text "That was an innocent!" for 2s. The NPC puffs into feathers and falls; nearby NPCs scatter (see Part 2, §G) | — (NPC has no screen) | A distant feather puff and scattering coos. No name, no score change shown |
| Miss (Seedshot fired, no hit) | Soft "whiff" sound, cooldown radial starts (8s — PROPOSED — AWAITING USER APPROVAL). No score change | — | A faint seed-pellet impact sound if nearby |
| Streak | Streak badge increments; on the second consecutive correct elimination in the same life, "+25" — PROPOSED — AWAITING USER APPROVAL — is added and shown as a separate float | — | — |
| Match end (timer 0:00 or first to 300 — PROPOSED — AWAITING USER APPROVAL for both the 5:00 duration and the 300-point target) | Full-screen "Match Over" transition, then the results screen (see §J.7) | Same | Same |

**Score display rule:** the HUD shows only the player's own score and the leader's score as a number (see §J.4). Full standings are shown only on the results screen, after the match ends.

### J.7 Results screen

| Element | Specification |
|---|---|
| Rank | 1st–8th, based on final score. Ties broken per Part 2, §C.5 (see OD-18) |
| Score | Final score, with a breakdown: correct eliminations × (+100 — PROPOSED — AWAITING USER APPROVAL), wrong eliminations × (−50 — PROPOSED — AWAITING USER APPROVAL), streak bonuses (+25 each — PROPOSED — AWAITING USER APPROVAL) |
| Correct / wrong | Two counts: "Humans spotted: n" and "Innocents hit: n" |
| Accuracy | Seedshots fired vs. hits (any pigeon hit counts as a hit for accuracy; a miss is a shot that hit nothing). Shown as a percentage and as "n / m" |
| XP | XP earned this match (see §H.4 for the XP rule — XP = match score, flat 100 XP per level — proposed), current XP total, level, and progress bar to the next level |
| Buttons | "Play Again" (re-queues immediately), "Main Menu", "Report Player" (see §L.6 — post-match report button) |
| Duration | The results screen has no timer; the player dismisses it. "Play Again" is the primary button |

### J.8 Settings and accessibility

**Settings and accessibility — PROPOSED — AWAITING USER APPROVAL (whole subsection).** All settings are available before a match and from the pause menu during a match (pause is only available in the MVP as a settings overlay; it does not pause the live match for other players).

| Setting | Options |
|---|---|
| Hand layout | Left/right hand layout swap — PROPOSED — AWAITING USER APPROVAL: swaps the joystick and the Aim/Seedshot/Fly button cluster, so left-handed players can move with the right thumb and act with the left |
| Joystick size | Small / Medium / Large — PROPOSED — AWAITING USER APPROVAL (default Medium). Joystick size changes the touch area, not the movement speeds |
| Look sensitivity | Slider, 0.5x–2.0x (default 1.0x) — PROPOSED — AWAITING USER APPROVAL. Scope sensitivity is a fixed fraction of this (50% — PROPOSED — AWAITING USER APPROVAL, see §J.5) |
| Colour-blind friendly feedback | On by default — PROPOSED — AWAITING USER APPROVAL: correct/wrong feedback uses **shape + colour, not colour alone** — a correct elimination shows a checkmark/tick shape and a rising float; a wrong elimination shows a cross shape and a falling float; the cooldown radial uses a sweeping shape as well as colour. No gameplay information is conveyed by colour alone |
| Text size | Small / Medium / Large — PROPOSED — AWAITING USER APPROVAL. Affects HUD numbers, timer, and menu text; does not change layout |
| Haptics toggle | On / Off (default On where the device supports it) — PROPOSED — AWAITING USER APPROVAL. Haptics: a light tap on firing, a stronger pulse on a correct elimination, a low buzz-pattern on a wrong elimination. Haptics never convey information that is not also shown visually |
| Mute / volume | Master mute toggle + separate sliders for Music/Ambience, Effects, and Voice (if voice is added post-MVP) — PROPOSED — AWAITING USER APPROVAL |
| Safe-area / notch handling | The HUD and menus respect the iPhone safe area on all devices, including Dynamic Island and the notch. No HUD element sits under the Dynamic Island or the home indicator. This is tested on the iPhone 12 Pro and on at least one notched and one Dynamic Island device in Phase 10 (proposed — PROPOSED — AWAITING USER APPROVAL) |
| Language | English in the MVP. Additional languages are post-MVP (see §N) |
| Tutorial replay | A "Replay How to Play" button in Settings, replaying the three screens from §J.2 |

---

## K. Audio and visual direction

### K.1 Art direction

**Art direction — PROPOSED — AWAITING USER APPROVAL (whole subsection): bright low-poly stylised, readable silhouettes, high contrast pigeon-vs-background, no photorealism.**

- **Style:** bright, clean, low-poly stylised 3D. Pigeons are faceted, chunky, and expressive — a few flat-shaded polygons per bird, with a clear head, beak, tail, and wing shapes. Buildings are flat-coloured blocks with simple window grids and parapets. The reference video's low-poly rooftop look is the general inspiration; our models, colours, and layout are original.
- **Palette (proposed):** warm pale sky (#F5E6C8 at noon — PROPOSED — AWAITING USER APPROVAL), pale building faces (cream, pale grey, pale terracotta), dark grey-blue pigeons (#5A6672 body — PROPOSED — AWAITING USER APPROVAL) with a green/purple neck sheen on close inspection only. The palette is chosen so a dark pigeon always reads against a pale roof, wall, or sky. No camouflage-coloured pigeons in the MVP.
- **Silhouette rule:** a pigeon must be recognisable by silhouette alone at 30m (maximum Seedshot range — PROPOSED — AWAITING USER APPROVAL): round body, small head, fanned tail, folded wings. NPC and human pigeons share the same silhouette — the game never distinguishes them by shape.
- **No photorealism.** No realistic textures, no photographic sky, no motion blur that hides movement. Readability beats realism at every decision. Lighting is a single warm directional sun plus soft ambient fill (proposed — PROPOSED — AWAITING USER APPROVAL); time-of-day and weather variation are post-MVP (Phase 9).
- **Scope view look:** the first-person/scope view is a circular mask with a darkened edge and a simple crosshair (original design), at 2.5x magnification — PROPOSED — AWAITING USER APPROVAL (the 2.5x scope is PROPOSED — AWAITING USER APPROVAL). The scope does not add a label, highlight, or outline to any pigeon.

### K.2 Animation feel

**Animation feel — PROPOSED — AWAITING USER APPROVAL (whole subsection): bouncy head-bob walk, readable takeoff.**

| Animation | Feel and purpose |
|---|---|
| Walk | Bouncy head-bob walk — PROPOSED — AWAITING USER APPROVAL: the head bobs forward on each step, the body rocks slightly, the tail lifts. The bob rate matches the walk speed (2.2 m/s — PROPOSED — AWAITING USER APPROVAL), so speed is readable from the animation alone |
| Run | Faster bob, body leans forward, wings half-open for balance. A running pigeon is visibly hurrying — and visibly not pecking |
| Idle | Head-bob slows, the pigeon looks left and right in short turns, occasionally preens. Idle is the "nothing to see here" pose; a human who stands idle too long in the open is still readable as idle, which is itself a behaviour (see Part 2, §D) |
| Peck | Quick double-peck: head down, head up, head down. NPCs peck in bursts of 2–4 pecks, then look up (see Part 2, §G). The player's Peck button reproduces exactly this burst pattern |
| Takeoff | Readable takeoff — PROPOSED — AWAITING USER APPROVAL: a visible crouch, a wing spread, and two strong flaps before the pigeon leaves the ground. Takeoff takes 0.4s (proposed — PROPOSED — AWAITING USER APPROVAL) and cannot be cancelled into a shot — a taking-off pigeon is committed and visible |
| Flight | Steady wing beats, body level, tail steering. Wing-beat rate is constant (not speed-linked) so flight is readable but not speed-revealing |
| Glide / landing | Wings spread flat, legs drop, a small hop on touchdown, then a 0.5s recovery (proposed — PROPOSED — AWAITING USER APPROVAL, see §J.5). Landing is audible (see §K.3) |
| Perch | Feet grip, body settles, head turns in slow scans. A perched pigeon's head turns are slower than a walking pigeon's — a subtle tell for observers who watch long enough |
| Hit / elimination | A feather puff (white-grey particles, no blood, no gore) and the pigeon tips over and fades within 1s. The game is non-graphic by design; elimination is a puff, not a depiction of harm |
| Scope transition | A 0.6s zoom-in (proposed — PROPOSED — AWAITING USER APPROVAL) from third-person to scope view, and the same back. No black flash, no disorientation |

### K.3 Sound categories

**All sounds are original or properly licensed — NOT copied from the reference video.** The reference video's audio was not transcribed in Phase 0 (no local transcription model was available) and its audio may include the poster's added music; it is not a sound source for this game. Every sound in this game must be either (a) recorded originally for this game, (b) synthesised originally, or (c) taken from a properly licensed library with the source and licence recorded in the asset/license register (Master Plan §4.5). No sound from the reference video, from *Pigeon Agents*, or from any other game is to be copied, ripped, or imitated.

| Category | Sounds (MVP) | Design notes |
|---|---|---|
| Coos | 4–6 coo variants (short coo, long coo, alarm coo, contented coo) — PROPOSED — AWAITING USER APPROVAL | NPCs coo on their own schedule; humans never coo in the MVP — there is no Coo control and humans do not coo automatically. Only NPCs coo, so a cooing bird is an NPC (see §D.6 Tell #8); a silent bird may be a human or a quiet NPC. Cooing is ambient, not a mechanic, and a human is never penalised for not cooing. Alarm coos trigger when NPCs scatter (see Part 2, §G) |
| Wing flaps | Takeoff flap burst, flight loop, landing flap | Takeoff and flight flaps are the loudest pigeon sounds — flight is audible at distance (see §K.4) |
| Footsteps / ground contact | Soft patter on pavement, softer on roof felt, landing thud | Footsteps are quiet; they confirm proximity, not identity. Running footsteps are louder than walking |
| Seedshot | Charge-up (0.2s), fire "thwip", pellet impact (soft seed patter) | The Seedshot — PROPOSED — AWAITING USER APPROVAL — sounds like a seed launcher, not a firearm: a soft pneumatic "thwip" and a patter of seeds. This is a deliberate identity choice — the tool is a seed-shooter, not a gun |
| Hit | Soft "thock" (hit) vs. "whiff" (miss) | Hit and miss are audibly distinct to the shooter only; distant players hear only the fire sound, not the result |
| Elimination | Feather puff (soft whoosh) + low thud | Non-graphic, gentle. The same sound for a human and an NPC elimination, so the sound does not reveal which was hit |
| Scoring | Correct: bright two-note chime; wrong: low buzz; streak: rising arpeggio | Scoring sounds are for the shooter only. They are the only sounds that differ between a correct and a wrong elimination, and only the shooter hears the difference |
| UI | Button tap, lobby ready chime, countdown beeps, match-end fanfare (short) | UI sounds are short and quiet; they never play over gameplay-critical sounds |
| Ambience | Distant traffic hum, wind, occasional distant bird calls (non-pigeon) | Rooftop Row ambience is a low, steady bed. It must never mask wing flaps or coos within 15m |

**Sounds NOT in the MVP:** voice chat, player voice lines, music tracks (the MVP uses ambience only, no music — proposed — PROPOSED — AWAITING USER APPROVAL), and per-player identifiable sounds. Music and voice are post-MVP design questions.

### K.4 Environmental and spatial audio

**Spatial audio requirements — PROPOSED — AWAITING USER APPROVAL (whole subsection).**

- **Distance attenuation:** every pigeon sound (coo, flap, footstep, landing) attenuates with distance and is inaudible beyond 30m (proposed — PROPOSED — AWAITING USER APPROVAL), matching the Seedshot range of 30m — PROPOSED — AWAITING USER APPROVAL — so the player can hear roughly as far as they can shoot. The attenuation curve is steep between 15m and 30m, so a sound's loudness gives a rough distance cue.
- **Directional coo cues:** coos and flaps are directional (stereo panning, and spatial positioning where the platform supports it). A player who hears a coo to the left can turn left and expect to find the bird. Direction is accurate to within roughly 30 degrees (proposed — PROPOSED — AWAITING USER APPROVAL); it is a cue, not a wallhack.
- **Occlusion (design intent):** sounds from behind a building or parapet are muffled (low-pass filtered) compared to sounds in the open. Full occlusion modelling is a Phase 2/8 matter; the design requirement is that a wall between listener and source must be audible as muffling, so players cannot hear through buildings as if they were not there.
- **Priority:** when many sounds play at once (a flock scattering), the system prioritises the nearest and loudest: the shooter's own actions first, then sounds within 10m, then the rest. The exact voice/priority budget is a Phase 2/8 decision.
- **No audio that reveals identity:** no sound is attached to a human player that is not also attached to an NPC. A human's footsteps, flaps, and landing sound exactly like an NPC's. The only identity-revealing audio is the shooter's own private scoring sounds (§K.3), which no other player hears.

### K.5 Gameplay feedback sounds

Every gameplay event that matters has both a visual and an audio signal, so the game is playable with sound off (visuals alone) and richer with sound on. No gameplay-critical information is conveyed by audio alone.

| Event | Visual | Audio |
|---|---|---|
| Seedshot ready (cooldown ends, 8s — PROPOSED — AWAITING USER APPROVAL) | Cooldown radial fills and brightens | Soft "click" (shooter only) |
| Seedshot fired | Pellet visible, small muzzle puff | "Thwip" (all nearby players hear the fire; only the shooter hears hit/miss) |
| Correct elimination (+100 — PROPOSED — AWAITING USER APPROVAL) | "+100" float, score pulses, feather puff | Bright two-note chime (shooter only) + puff/thud (nearby) |
| Wrong elimination (−50 — PROPOSED — AWAITING USER APPROVAL) | "−50" float in penalty colour with cross shape, score pulses red | Low buzz (shooter only) + puff/thud (nearby) |
| Match timer under 30s | Timer turns red | Single soft tick per 10s remaining (proposed — PROPOSED — AWAITING USER APPROVAL) |
| Respawn | Countdown numbers 5–4–3–2–1 — PROPOSED — AWAITING USER APPROVAL (the 5s respawn is PROPOSED — AWAITING USER APPROVAL) | Soft beeps (eliminated player only) |

### K.6 Originality rule (stated explicitly)

**ORIGINALITY RULE — REQUIRED (Master Plan §4.5) and restated here so no implementer can miss it:** use original or properly licensed models, animations, sounds, textures, code, and other assets. Record source and licence for every asset. **Do not copy the reference game's protected assets, UI, audio, branding, or code.** Do not copy *Pigeon Agents'* name, logo, UI layout, sound effects, music, pigeon models, map layouts, or text. The reference video is inspiration for the broad gameplay idea only (pigeons hiding among pigeons, scope aiming on a rooftop). Our game's title, art, UI, audio, maps, and code are original. Any asset that cannot be shown to be original or properly licensed is not used.

---

## L. Multiplayer and competitive integrity

*Design level only. No architecture selection is made in this section. Engine, backend, server architecture, hosting provider, networking library, and protocol are Phase 2 decisions. This section states what the design requires Phase 2 to provide; it does not choose how Phase 2 provides it.*

### L.1 Fair gameplay (design requirements)

1. **Same rules for everyone.** Every human player has the same movement speeds (walk 2.2 / run 3.8 / flight 7 m/s — PROPOSED — AWAITING USER APPROVAL), the same Seedshot (PROPOSED — AWAITING USER APPROVAL) with the same 8s cooldown, 30m range, and 2.5x scope — PROPOSED — AWAITING USER APPROVAL (each of those Seedshot numbers is PROPOSED — AWAITING USER APPROVAL), the same 5s respawn and 3s spawn grace — PROPOSED — AWAITING USER APPROVAL, and the same scoring (+100 correct / −50 wrong — PROPOSED — AWAITING USER APPROVAL for both numbers). No player, device, or purchase changes these numbers.
2. **Same information for everyone.** No player receives information another player does not also receive, except their own private score and their own private scoring sounds. In particular, no player is told which pigeons are human.
3. **No pay-to-win.** See §M. Cosmetics never change speed, range, cooldown, stamina, or score.
4. **Spawn fairness.** Spawn points are assigned randomly each match; no player spawns twice in a row at the same point in the same match (proposed — PROPOSED — AWAITING USER APPROVAL). Spawn grace (3s — PROPOSED — AWAITING USER APPROVAL) protects every player equally.
5. **Match length fairness.** The match ends at 5:00 — PROPOSED — AWAITING USER APPROVAL — or at first to 300 points — PROPOSED — AWAITING USER APPROVAL — for everyone simultaneously. No player can extend or shorten the match.

### L.2 Score validation (design requirement)

**Score validation rule — PROPOSED — AWAITING USER APPROVAL: the server validates every elimination and every score change; client-reported scores are rejected.**

- The client may *request* an elimination ("I fired the Seedshot — PROPOSED — AWAITING USER APPROVAL — at this aim direction at this time") and may *display* a provisional result, but the score only changes when the server confirms it.
- The server is the authority on: whether the shot was in range (30m — PROPOSED — AWAITING USER APPROVAL), whether the cooldown had elapsed (8s — PROPOSED — AWAITING USER APPROVAL), whether the target was a human or an NPC at the moment of the shot, whether the shooter was alive and not in spawn grace, and what the resulting score is (+100 or −50 — PROPOSED — AWAITING USER APPROVAL for both numbers; +25 streak — PROPOSED — AWAITING USER APPROVAL where applicable).
- A client that sends a score claim ("I scored +100") without a matching validated elimination has the claim rejected and the event logged. Repeated invalid claims are a moderation signal (see §L.6).
- The exact server implementation (authoritative server, client prediction, reconciliation method) is a Phase 2 decision. The design requirement is only that the server, not the client, is the source of truth for scores — consistent with Master Plan §4.3 (server authority for competitive outcomes).

### L.3 Latency tolerance (design requirement)

**Latency tolerance — PROPOSED — AWAITING USER APPROVAL: the design tolerates up to 150ms of round-trip latency without the game feeling unfair.**

- The design tolerates latency by making the game slow and observational rather than twitch-based: pigeons move at 2.2–7 m/s, the Seedshot fires at most once per 8s — PROPOSED — AWAITING USER APPROVAL (the 8s cooldown is PROPOSED — AWAITING USER APPROVAL), and identification takes seconds of watching. A 150ms delay does not decide a shot the way it would in a fast shooter.
- **Shot validation at fire moment, with server reconciliation — PROPOSED — AWAITING USER APPROVAL:** a shot is validated against the positions of shooter and target at the moment of firing (as the server reconstructs it), not against their positions when the server receives the message. If the target moved between firing and receipt, the server reconciles using the fire-moment state. The exact reconciliation algorithm is a Phase 2 decision; the design requirement is that a player with 150ms latency is not punished for latency alone.
- Above 150ms, the design degrades gracefully: the player's own movement remains responsive (client-side prediction is assumed but not specified here — Phase 2), while eliminations may take slightly longer to confirm. The HUD shows a "Connection" indicator (green / amber / red — proposed — PROPOSED — AWAITING USER APPROVAL) when latency exceeds 150ms, so the player knows the game is degraded rather than broken.
- Matchmaking should prefer low-latency matches where possible (proposed — PROPOSED — AWAITING USER APPROVAL); the exact matchmaking rule is a Phase 2/6 matter.

### L.4 Cheating prevention (design requirements)

1. **No client-side score.** Scores live on the server (see §L.2). Editing a local value cannot change the match result.
2. **Do not send hidden human identities to clients — PROPOSED — AWAITING USER APPROVAL (design rule).** Clients receive only behaviour: positions, movement states, and animation states for every pigeon, human and NPC alike. No client ever receives a flag, ID, or marker that says "this pigeon is human". A modified client that inspects its own network data therefore learns nothing that a fair client does not also see. This is the single most important anti-cheat design rule in this game, because the whole game is about hiding identity: if identity leaks to the client, the game is broken, not merely cheated.
3. **No wallhack-friendly data.** Clients receive position updates only for pigeons within a relevance radius (proposed: 40m — PROPOSED — AWAITING USER APPROVAL, slightly beyond the 30m Seedshot range — PROPOSED — AWAITING USER APPROVAL) and only for pigeons that could plausibly be seen or heard. A client does not receive the positions of pigeons on the far side of the map behind buildings. The exact relevance and interest-management scheme is a Phase 2/6 decision.
4. **No aim assistance that reveals identity.** The scope view has no aim assist, no magnetism, and no highlight in the MVP (proposed — PROPOSED — AWAITING USER APPROVAL). Aim assist, if ever added, must apply equally to human and NPC targets and must not snap preferentially to humans.
5. **Rate limits on actions.** The server rejects Seedshot requests more frequent than the 8s cooldown — PROPOSED — AWAITING USER APPROVAL — and rejects movement updates that imply impossible speeds (faster than 7 m/s flight — PROPOSED — AWAITING USER APPROVAL, or teleportation). The exact thresholds and penalties are Phase 2/6 matters.
6. **No client authority over NPCs.** NPC positions and behaviour are server-simulated or server-validated (the choice is Phase 2/5/6). A client cannot move, remove, or reveal NPCs.

### L.5 Match consistency, disconnects, and reconnects (design requirements)

The disconnect rule in this section is identical to §C.7 — one rule, stated in both places so neither section can drift. (Revision 2 correction: the old §L.5 said 10s / eliminable for +100 / spectator rejoin. That version is deleted.)

| Situation | Design behaviour — PROPOSED — AWAITING USER APPROVAL (whole table) |
|---|---|
| Player disconnects mid-match | Their pigeon becomes dormant: it stands still, cannot move, aim, or be controlled. **It cannot be eliminated** — the server raycast ignores it, a shot at it counts as a miss, and no message is shown, so it is indistinguishable from a resting NPC (§C.7) |
| Player reconnects within 30s | They resume control of the same pigeon, at the same position, with the same score, and with a fresh 3-second spawn grace (§C.4) |
| Player reconnects after 30s (already removed) | They do not re-enter the current match. They are marked "Left" on the results screen; their score stands but they cannot rank 1st. They may join the next match. **No spectator rejoin** — there is no spectator mode in the MVP (§C.8) |
| Player disconnects in the last 30s | The match continues; their score stands as it was. No bot takes over their pigeon |
| Server / match host fails | The match ends and all players return to the lobby with a "Match interrupted" message and no score recorded (proposed). No partial scores are kept |
| All but one human disconnects | The match continues with the remaining human(s) and NPCs until the timer ends or the 300-point target is reached — PROPOSED — AWAITING USER APPROVAL for both the 5:00 duration and the 300-point target. A match does not end early because players left |
| Match state divergence | If two clients disagree about a score, the server's record wins (see §L.2). The results screen shows the server's record |

**Spectators — PROPOSED — AWAITING USER APPROVAL:** no live spectators in the MVP. A player who is eliminated watches a respawn countdown, not the match. A player who disconnects and is removed does not watch the match either. Full spectator mode (for friends, tournaments, or replays) is post-MVP.


### L.6 Player reporting and moderation (design requirements)

**Post-match report button — PROPOSED — AWAITING USER APPROVAL.** On the results screen, each other player's row has a "Report" button. Reporting is post-match only, so it cannot be used to harass a player mid-match.

**3 report categories — PROPOSED — AWAITING USER APPROVAL:**

| Category | Meaning | Action (design intent) |
|---|---|---|
| Cheating / exploiting | The player appeared to know identities, shoot through walls, or move impossibly | Report is logged with the match ID and the server's event log for review. Repeated reports against the same player flag the account for review (Phase 2/6 tooling) |
| Harassment / abusive behaviour | Abusive name, abusive chat/voice (if chat/voice exist post-MVP), or targeted griefing | Report is logged. In the MVP there is no in-match chat, so this category covers names and post-match behaviour only |
| Inappropriate name / content | Offensive player name or cosmetic combination | Report is logged; the name is reviewed. The MVP has no custom names beyond the account name, so this is a forward-looking category |

**Mute / block — post-MVP.** There is no mute or block in the MVP because there is no in-match chat or voice in the MVP. Mute/block is post-MVP, to be designed when chat or voice is added. The MVP's only social tools are the post-match report button and the ability to leave a lobby before the match starts.

**Moderation principles:** reports are never shown to the reported player; a single report never bans anyone; the server log, not the report count alone, decides action. The exact moderation tooling, data retention, and appeal process are Phase 2/6/11 matters (privacy, account/data handling, and platform compliance).

---

## M. Monetization and live operations

### M.1 Principles — ethical, non-pay-to-win only

1. **Never pay-to-win.** No purchase changes movement speed, Seedshot range/cooldown/scope, stamina, respawn time, score, or identification ability. This is a hard rule, not a preference.
2. **Cosmetics only.** Purchases change how a pigeon looks, not how it plays — and never in a way that makes a pigeon harder or easier to identify (see §M.2).
3. **No loot boxes with gameplay items.** There are no loot boxes containing gameplay-affecting items, because there are no gameplay-affecting items to put in them (see §M.5).
4. **No ads interrupting matches in the MVP.** No interstitial or video ads during a match, in the lobby countdown, or on the results screen in the MVP. Post-MVP advertising, if ever considered, must be opt-in (e.g. a rewarded ad for a cosmetic) and never mid-match.
5. **A child-safe default.** The game is about pigeons, not violence. Monetization copy is plain, prices are shown up front, and there is no "limited-time pressure" timer on cosmetic purchases in the MVP.

### M.2 Cosmetic monetization (proposed catalogue)

**Cosmetic monetization — PROPOSED — AWAITING USER APPROVAL (whole subsection).** All cosmetics are visual only and are checked against the identification rule: a cosmetic must not make its wearer easier or harder to spot than a plain pigeon at 30m. **NPCs draw cosmetics from the same pool as players at the same rates (§G.8), so no cosmetic can identify a human.**

| Cosmetic type | Examples (proposed) | Price model (proposed) |
|---|---|---|
| Feather tints | Grey-blue (default), warm brown, pale cream, slate, speckled | 3 free starter tints in the MVP (see §M.4); additional tints purchasable or earnable post-MVP. Tints are muted, natural pigeon colours only — no neon, no glow, no high-contrast patterns that would break camouflage or create an advantage |
| Hats | Tiny beanie, straw hat, paper crown, headband | Purchasable / earnable post-MVP. Hats are small and sit on the head; they do not change the silhouette at range. **NPCs wear hats too, drawn from the same pool at the same rates as players (§G.8), so a hat carries no information about whether a pigeon is human. A hat is never a tell.** |
| Trails | Feather puff trail on takeoff, seed sparkle on landing | Purchasable / earnable post-MVP. Trails appear on takeoff/landing and are visible to others for 1s. **NPCs also show trails at the same rates (§G.8), so a trail carries no information about whether a pigeon is human.** |
| Scope skins | Different crosshair shapes, scope rim colours | Purchasable post-MVP. Scope skins affect only the shooter's own scope view, never the target |

### M.3 Progression rewards

**Progression rewards — PROPOSED — AWAITING USER APPROVAL (whole subsection).** Progression is by play, not by payment. This section does **not** define its own XP formula — it uses §H.4, which is the single XP rule for the whole GDD. (Revision 2 correction: the old §M.3 defined a second, incompatible XP system — 10 XP per correct elimination, 5 XP per match, 5 XP per win, with rising level thresholds. That system is deleted.)

- **XP:** XP = match score (positive score only; a negative match score earns 0 XP, never negative XP) — see §H.4. XP is shown on the results screen (see §J.7) and in Profile.
- **Levels:** 100 XP per level, flat — Level 1 → 2 needs 100 XP, and every level after that needs another 100 XP (not increasing) — see §H.4. Levelling up unlocks a free cosmetic (a tint or a hat) on a fixed track — the track is visible in Profile so the player knows what comes next. Hats are post-MVP (§H.5); the MVP track unlocks only the 3 free starter tints.
- **Daily first-win bonus:** +50 XP for the first match win of the day — post-MVP only (§H.6). There is no separate +5 XP win bonus.
- **Daily / weekly goals (post-MVP):** "Play 3 matches", "Spot 5 humans", "Win a match" — small XP bonuses. No goal requires a purchase. Daily goals are post-MVP (see §N).
- **Retention without pressure:** no energy system, no stamina that gates matches, no "come back or lose it" timer in the MVP. A player can play as many matches as they like, whenever they like.


### M.4 Seasonal content (post-MVP)

Seasonal content is post-MVP. The design sketch is: a 4–6 week season (proposed — PROPOSED — AWAITING USER APPROVAL) with a free track and an optional paid track, both cosmetic-only, themed to the season (for example a winter rooftop with snow props and a warm scarf cosmetic). Seasons never change core rules, never add a paywalled map in the MVP period, and never remove a cosmetic a player has already earned. The exact season length, pricing, and content are open decisions for a post-MVP live-operations plan, not for this GDD.

### M.5 What is NOT in the MVP — monetization is OUT of the MVP

**Monetization is OUT of the MVP — PROPOSED — AWAITING USER APPROVAL.** The MVP has **3 free starter tints only** — PROPOSED — AWAITING USER APPROVAL — and no store, no purchases, no currency, and no ads. The three starter tints are: (1) Grey-blue (default), (2) Warm brown, (3) Pale cream — PROPOSED — AWAITING USER APPROVAL. Choosing a tint in the MVP is free, instant, and reversible. The store UI, paid cosmetics, XP shop, and seasons are all post-MVP (see §N). The reason is scope: the MVP must prove the identification loop, not the store. Adding payments, receipts, and App Store review for in-app purchases before the core game is proven would delay the game for no gameplay benefit.

**Prohibited, in MVP and after:** no loot boxes with gameplay items; no pay-to-win purchases; no purchase that reveals human identities, extends Seedshot range, shortens the 8s cooldown — PROPOSED — AWAITING USER APPROVAL (the 8s cooldown is PROPOSED — AWAITING USER APPROVAL), increases stamina, or changes score values (+100 / −50 — PROPOSED — AWAITING USER APPROVAL for both numbers). No ads interrupting matches in the MVP (see §M.1).

---

## N. MVP definition

### N.1 How to read the table

| Classification | Meaning |
|---|---|
| Essential for first playable prototype | Needed for the greybox / single-machine prototype (Phase 3). Without it, the core loop cannot be tested at all. "Prototype" here means the first playable build, not the finished game |
| Essential for first online playable version | Needed for the first version real players can play together online. A feature can be prototype-essential and also online-essential (it appears once, with the earlier classification taking precedence in the table where a feature is needed at both stages — see the notes column) |
| Post-MVP | Planned, but not in the first online playable version. Built after the core loop is proven online |
| Optional-future | An idea to consider later. May never be built. Included so the idea is recorded, not lost |

**Scope rule:** if a feature is not in the table, it is not in the MVP. The MVP is the "Essential" rows only. The table is the scope control for Phases 3–6.

**Environment realism check (Phase 0):** the MVP is scoped for the environment Phase 0 verified — a headless Linux VM with no GPU (greybox and headless testing on the VM; visual testing on Masum's PC: Windows 11 Pro 25H2, Ryzen 5 5600G, 32 GB RAM, Integrated Radeon graphics) and an iPhone 12 Pro as the test device, with Mac/Xcode as an external dependency for the iOS build. That is why the MVP is one small map, one tool, low-poly art, and no voice/chat/music: it is the largest game that can be built and tested honestly in that environment.

### N.2 MVP feature table (37 rows — one identical inventory, shared with MVP-Scope.md)

This table and `MVP-Scope.md` contain the **same** 37 rows, with the same numbers, names, and classifications. 36 rows are MVP features (18 prototype + 18 online); row 37 is post-MVP. (Revision 2 correction: the old §N.2 had 32 rows with 3 internal duplicates, no Listen row, no scope-glint row, no touch-controls row, and a 10-state animation count against §E.7's 16. All of that is fixed here.)

| # | Feature | Classification | Notes |
|---|---|---|---|
| 1 | Third-person pigeon movement — walk 2.2 / scurry 3.8 m/s at full joystick deflection — PROPOSED — AWAITING USER APPROVAL | Essential for first playable prototype | APPROVED camera: third-person during movement. Left virtual joystick (§J.5) |
| 2 | First-person/scope aiming (2.5x — PROPOSED — AWAITING USER APPROVAL) | Essential for first playable prototype | APPROVED camera: first-person/scope while aiming. Hold Aim, drag to look (§J.5); movement capped at 1.0 m/s while scoped (§F.2.4) |
| 3 | Flight: takeoff via Fly button after 1s run-up (or instant from perch), hold-to-fly, release-to-glide/land (7 m/s, 6s stamina — PROPOSED — AWAITING USER APPROVAL) | Essential for first playable prototype | Fly button only — no double-tap joystick takeoff (§J.5). One canonical state machine in §E.3 (transitions 1–11) |
| 4 | Perching (12+ perch points — PROPOSED — AWAITING USER APPROVAL) | Essential for first playable prototype | Perch state, look-around (§I.5, §K.2) |
| 5 | Peck interaction near seed piles (context Peck button; tap = one peck, repeated taps chain into a 2–6s / 3–8-peck bout) | Essential for first playable prototype | The blending action (§J.5). No points, no cooldown |
| 6 | Correct elimination +100 — PROPOSED — AWAITING USER APPROVAL | Essential for first playable prototype | Score shown top-centre (§J.4) |
| 7 | Wrong NPC elimination −50 — PROPOSED — AWAITING USER APPROVAL (streak resets) | Essential for first playable prototype | Score shown top-centre (§J.4) |
| 8 | Match timer 5:00 — PROPOSED — AWAITING USER APPROVAL; first to 300 or highest at timer — PROPOSED — AWAITING USER APPROVAL; tie-break most correct → fewest wrong → earliest last correct (OD-18) | Essential for first playable prototype | §C.5 |
| 9 | Respawn (5s — PROPOSED — AWAITING USER APPROVAL) + spawn grace (3s — PROPOSED — AWAITING USER APPROVAL) | Essential for first playable prototype | §C.4, §F.6 |
| 10 | NPC pigeons — greybox behaviour (Idle, Peck/Forage, Wander, Perch + Startled/Scatter on foot) | Essential for first playable prototype | Phase 3 placeholder NPC; full 8-state AI is Phase 5 (§G.2). Prototype may start with fewer NPCs and scale up |
| 11 | NPC flocking (drift to seed pile / flock centre, 0.5–1.5m spacing) | Essential for first playable prototype | §G.4; typical 4–12 pigeons per pile — PROPOSED — AWAITING USER APPROVAL |
| 12 | NPC reactions: scatter on elimination, alarm coo | Essential for first playable prototype | Makes wrong eliminations costly in information as well as points (§G.5) |
| 13 | MVP map "Rooftop Row" (70m × 50m, 3 rooftops + street, 8 spawns, 4 seed piles, 3 water points, 12+ perches — PROPOSED — AWAITING USER APPROVAL) | Essential for first playable prototype | Map name, size, and counts are PROPOSED — AWAITING USER APPROVAL. Greybox first (Phase 3) (§I) |
| 14 | Sightline rule (no sightline > 30m — PROPOSED — AWAITING USER APPROVAL) + cover every 8–10m — PROPOSED — AWAITING USER APPROVAL + map boundaries (invisible walls + parapets, auto-glide back, no fall damage in MVP) | Essential for first playable prototype | Checked in the greybox (§I.4, §I.8) |
| 15 | Touch controls: joystick, camera drag, Aim, Seedshot button, Fly button, Peck / Drink context buttons, Pause button | Essential for first playable prototype | §J.5. One name per control (§J.1). Listen is online-only (row 24) — no LISTEN button in the prototype HUD |
| 16 | HUD: score top-centre, timer top-right, cooldown radial near Aim, streak indicator | Essential for first playable prototype | Layout per §J.4. No minimap, no elimination feed in the MVP. The Listen cooldown display belongs to the online HUD (row 24) |
| 17 | Main menu + How to Play (3 screens) | Essential for first playable prototype | §J.2 |
| 18 | Pigeon model + 12 placeholder animation states (Idle, Walk, Scurry, Turn, Peck, Takeoff, Flap, Glide, Land, Perch idle, Hit, Eliminated) | Essential for first playable prototype | Greybox placeholders first (Phase 3); finished model + 4 further states (Drink, Scatter, Scope/Aim, Rest) in Phase 4 (§E.7). All original or properly licensed (§K.6) |
| 19 | Seedshot elimination tool — PROPOSED — AWAITING USER APPROVAL (8s cooldown, 30m range, 2.5x scope, 0.6s scope-in, hipfire 8° / scoped 1.5°, no ammo, 0.3s re-entry delay) | Essential for first online playable version | The five baseline proposals: Seedshot is PROPOSED — AWAITING USER APPROVAL; its 8s cooldown, 30m range, and 2.5x scope are PROPOSED — AWAITING USER APPROVAL. The prototype tests aiming with a placeholder shot; the online version needs the real tool, cooldown, and range (§F) |
| 20 | Streak bonus +25 per consecutive correct elimination beyond the first — PROPOSED — AWAITING USER APPROVAL | Essential for first online playable version | §H.1. The prototype proves the loop with +100/−50 alone |
| 21 | Human players 4–8 (min 4, recommended 6, max 8 — PROPOSED — AWAITING USER APPROVAL) | Essential for first online playable version | The 4–8 player count is PROPOSED — AWAITING USER APPROVAL. Prototype may use 1 human + NPCs |
| 22 | NPC counts 24/30/36 — PROPOSED — AWAITING USER APPROVAL + NPC replacement (eliminated NPC replaced after ~10s, capped at starting count) | Essential for first online playable version | §C.1, §G.8 |
| 23 | NPC behavioural variation (personality seeds, ±20% jitter, deliberate imperfections) | Essential for first online playable version | §G.7; the 10-second test is the Phase 5 gate |
| 24 | Listen cue (LISTEN button, hold max 3s, 5s cooldown, direction-only arc toward the nearest cooing bird) — PROPOSED — AWAITING USER APPROVAL | Essential for first online playable version | §D.5, §J.4/§J.5. Online only — the LISTEN button and its cooldown radial appear in the online HUD, not the prototype HUD (rows 15–16) |
| 25 | Scope glint (0.5s on scope-in — PROPOSED — AWAITING USER APPROVAL) | Essential for first online playable version | §F.7 |
| 26 | Matchmaking lobby (queue, 30s countdown, one 30s extension, cancel if <4, no Ready button) | Essential for first online playable version | §C.2, §J.3; no bot backfill |
| 27 | Online match creation + joining | Essential for first online playable version | Design requirement; implementation Phase 2/6 |
| 28 | Server-validated hit detection and scores (client claims rejected) | Essential for first online playable version | §L.2. Design requirement; implementation Phase 2/6 |
| 29 | Latency tolerance to 150ms, fire-moment validation with reconciliation — PROPOSED — AWAITING USER APPROVAL | Essential for first online playable version | §L.3. Design requirement; implementation Phase 2/6 |
| 30 | Results screen (rank, score breakdown, correct/wrong, accuracy, XP) | Essential for first online playable version | §J.7. Correct +100 / wrong −50 in the breakdown are PROPOSED — AWAITING USER APPROVAL. Leavers cannot rank 1st (§C.7, §H.3) |
| 31 | Settings + accessibility (hand swap, joystick size, colour-blind shape+colour, text size, haptics, mute) | Essential for first online playable version | §J.8. Prototype may have a subset; the online version needs the full set |
| 32 | Sound: coos, flaps, footsteps, Seedshot, hit/miss, elimination, scoring, UI, ambience (all original/licensed) | Essential for first online playable version | Seedshot sounds are for the Seedshot tool — PROPOSED — AWAITING USER APPROVAL. Prototype may use placeholder tones; the online version needs the real set (§K.3) |
| 33 | Spatial audio: distance attenuation + directional coos | Essential for first online playable version | §K.4. Prototype may use plain stereo; the online version needs attenuation/direction |
| 34 | Post-match report button (3 categories) | Essential for first online playable version | §L.6. 3 categories are PROPOSED — AWAITING USER APPROVAL. Mute/block is post-MVP |
| 35 | XP + levels + 3 free starter tints (Grey-blue, Warm brown, Pale cream; no store, no purchases) | Essential for first online playable version | XP = match score, flat 100 XP per level (§H.4). Monetization is OUT of the MVP except these 3 free tints — PROPOSED — AWAITING USER APPROVAL (§M.5) |
| 36 | Disconnect / reconnect handling (30s grace, dormant pigeon un-targetable, removed after 30s, "Left" cannot rank 1st) | Essential for first online playable version | §C.7, §L.5. The 30s grace is PROPOSED — AWAITING USER APPROVAL |
| 37 | Cosmetic store (hats, trails, extra tints; cosmetics-only, never pay-to-win) | Post-MVP | §M.2, §M.5. NPCs draw from the same cosmetic pool (§G.8) |


### N.3 Post-MVP features (not in the MVP)

| Feature | Classification | Notes |
|---|---|---|
| Minimap | Post-MVP | Explicitly NOT in the MVP (§J.4). Must not reveal human identities if added |
| Anonymous elimination feed (no names) | Post-MVP | No elimination feed in the MVP (§J.4); any post-MVP feed must show no names, so it cannot reveal whether a target was human or NPC |
| Parties, friends list, private lobbies | Post-MVP | Lobby is queue-only in the MVP (§J.3) |
| Ranked queue / seasons (ranked) | Post-MVP | Casual matches only in the MVP |
| Spectator mode / replays | Post-MVP | No live spectators in the MVP (§L.5) |
| Voice chat / in-match text chat | Post-MVP | No chat in the MVP; mute/block depends on this (§L.6) |
| Music tracks | Post-MVP | Ambience only in the MVP (§K.3) |
| Store, paid cosmetics, currency, seasons (live-ops) | Post-MVP | Monetization OUT of MVP (§M.5) |
| Daily / weekly goals | Post-MVP | XP exists in the MVP; goals do not (§M.3) |
| Forest / desert / island-coastal maps | Post-MVP | One map ("Rooftop Row" — PROPOSED — AWAITING USER APPROVAL) in the MVP (§I.10) |
| Bot backfill (human-mimicking bots in lobbies) | Post-MVP | Never a silent substitute in the MVP (§C.2); only as an explicitly labelled practice mode, if ever |
| Mute / block players | Post-MVP | Depends on chat/voice (§L.6) |
| Aim assist tuning | Post-MVP | Phase 10 tuning question; no aim assist in the MVP (§F) |
| Fall damage | Post-MVP | No fall damage in the MVP (§I.8); see OD-19 |

**Optional-future (recorded, no commitment):** cross-platform play beyond iPhone; user-created maps / map editor; clan / flock team play.
| Time-of-day / weather variation | Post-MVP | Single daylight setting in the MVP (Phase 9) |
| Fall damage | Post-MVP | No fall damage in the MVP (§I.8) |
| Additional languages | Post-MVP | English only in the MVP (§J.8) |
| Additional elimination tools | Post-MVP | One tool only in the MVP: Seedshot — PROPOSED — AWAITING USER APPROVAL |

### N.4 Optional-future ideas (may never be built)

| Idea | Classification | Notes |
|---|---|---|
| Tournament mode | Optional-future | Needs spectator mode + ranked queue first |
| Clan / team play (2v2, 3v3) | Optional-future | The MVP is free-for-all; team rules would change identification fundamentally — a separate design pass |
| Map editor / custom lobbies | Optional-future | Large scope; revisit after the first map is proven |
| Cross-platform (Android / PC) | Optional-future | iPhone-first is the project premise (see §J.1). Any other platform is a separate decision |
| AR mode | Optional-future | Not in scope for this GDD; listed only so the idea is recorded |

### N.5 What the MVP deliberately leaves out (and why)

- **One map, one tool, one mode.** The MVP proves one thing: can strangers hide among pigeons, spot humans, and score fairly in 5:00 — PROPOSED — AWAITING USER APPROVAL (the 5:00 duration is PROPOSED — AWAITING USER APPROVAL)? Everything else is a distraction until that question is answered yes.
- **No minimap, no elimination feed, no chat.** Each of those would leak information (positions, identities, social pressure) that the core game depends on withholding. They are post-MVP precisely because they need identity-safe designs first.
- **No store.** Payments before the game is proven would add App Store review, receipts, and refund handling to a prototype. The 3 free starter tints — PROPOSED — AWAITING USER APPROVAL — give players self-expression without a store.

---

## O. Risks and unresolved decisions

### O.1 Gameplay risks

| # | Risk | Impact if it happens | Mitigation in this design |
|---|---|---|---|
| G1 | **Identification is too easy.** Humans stand out (they move purposefully, they fly to good spots, they never peck long enough) and every match becomes a shooting gallery | The core fantasy collapses; the game is a shooter with pigeon skins | NPC variation (§N #14), Peck button (§J.5), flock zones with 4–6 birds in view, no labels/highlights, and playtesting the human-vs-NPC confusion rate in Phase 3 (target: a new player should be wrong at least as often as right in their first matches — proposed playtest target, PROPOSED — AWAITING USER APPROVAL) |
| G2 | **Identification is too hard.** Humans are indistinguishable, players shoot at random, and matches are decided by luck and by who is willing to eat the −50 — PROPOSED — AWAITING USER APPROVAL — penalty most often | Frustration; random shooting; the penalty feels unfair | Tells are designed to be learnable (see Part 2, §D): movement purpose, flight timing, perch choice, peck rhythm. The scope (2.5x — PROPOSED — AWAITING USER APPROVAL) and the 8s cooldown — PROPOSED — AWAITING USER APPROVAL — force observation before shooting. Balance is tuned in Phase 3/5 playtests, not assumed here |
| G3 | **Camping / perch dominance.** One roof or perch lets a player see and shoot the whole map | Every match becomes a fight for one spot; the map's other areas are dead | Sightline cap 30m (§I.4), cover every 8–10m, Roof C has no seed pile, perches are exposed, and scoped players move at most 1.0 m/s (§F.2.4). Playtest: no perch may account for more than ~25% of eliminations in a match (proposed target — PROPOSED — AWAITING USER APPROVAL) |
| G4 | **Flight breaks the game.** Flight (7 m/s, 6s — PROPOSED — AWAITING USER APPROVAL) lets humans escape every bad spot and cross the map faster than observers can track | Ground play and flock-hiding become irrelevant | Flight is loud, visible, stamina-limited, and cannot shoot while airborne; landing has a 0.5s recovery. If playtests show flight dominance, the first tuning lever is stamina (6s — PROPOSED — AWAITING USER APPROVAL), not a redesign |
| G5 | **The 5:00 match drags or rushes.** 5:00 — PROPOSED — AWAITING USER APPROVAL — may be too long if eliminations are rare, or too short if the 300-point target — PROPOSED — AWAITING USER APPROVAL — is reached in 2 minutes | Matches feel empty or truncated; the first-to-300 rule and the timer fight each other | Both end conditions exist so the faster one wins. If playtests show most matches ending by score, raise the target or lengthen the timer; if most end by timer with low scores, lower the target. The numbers are proposals, not fixed (see §O.6, UD-2) |

### O.2 Balance risks

| # | Risk | Impact | Mitigation / tuning levers (in order) |
|---|---|---|---|
| B1 | **+100 / −50 is miscalibrated.** +100 correct and −50 wrong — PROPOSED — AWAITING USER APPROVAL for both numbers — may make random shooting profitable (if a player guesses right 1 time in 3, they profit) or may make shooting never worth it | Either the penalty is meaningless or the game is too passive | The break-even guess rate at +100/−50 is 1 correct per 2 wrong (expected value zero). If playtests show guessing is profitable, the first lever is the penalty (−50 → −75 or −100); if shooting is too rare, the first lever is the reward (+100 → +125). Both numbers are PROPOSED — AWAITING USER APPROVAL and are the first balance patch, not a redesign |
| B2 | **Streak bonus (+25 — PROPOSED — AWAITING USER APPROVAL) snowballs.** A good spotter pulls away and the match is decided early | Losing players stop trying; the timer becomes a wait | Streak resets on death and on a wrong elimination (see Part 2, §H). If snowballing persists, cap the streak bonus or remove it — it is a proposal, not a core rule |
| B3 | **Seedshot cooldown (8s — PROPOSED — AWAITING USER APPROVAL) is too long or too short.** Too long: players watch and never act. Too short: the map becomes a shooting range | Pacing breaks in either direction | 8s is the starting proposal. Tuning range for playtests: 6–10s (proposed — PROPOSED — AWAITING USER APPROVAL). Cooldown is a single number and the cheapest balance lever in the game |
| B4 | **NPC count (24/30/36 — PROPOSED — AWAITING USER APPROVAL) is wrong for the map.** Too few: humans stand out. Too many: the map is crowded, performance suffers, and counting birds is impossible | Identification or performance breaks | NPC count scales with human count (see §I.1). If 30 NPCs crowd "Rooftop Row", reduce the per-pile allocation before reducing the total; if humans stand out, increase variation before increasing the count |
| B5 | **Spawn camping.** A player learns the 8 spawn points (PROPOSED — AWAITING USER APPROVAL) and waits near one | Newly spawned players are eliminated during or just after grace | No spawn point is visible from a perch (§I.4), spawn assignment is random, and grace is 3s (PROPOSED — AWAITING USER APPROVAL). If camping persists, add spawn-point randomisation per match (which spawn points are active) — a post-MVP tuning option |

### O.3 Technical design dependencies — what Phase 2 must resolve (without deciding them here)

This draft **does not** select an engine, backend, server architecture, hosting provider, networking library, or protocol. The items below are design requirements Phase 2 must answer. Each is phrased as a question for Phase 2, not as a choice.

| # | Phase 2 must decide | Why the design needs it | Design constraint Phase 2 must respect |
|---|---|---|---|
| T1 | Game engine and version | The GDD's 3D, animation, navigation, and iOS export requirements must be met by one engine | Must support iPhone export and signing via macOS/Xcode (Phase 0: Xcode is an external dependency); must run the greybox on the Linux VM headless and on Masum's Windows PC (Ryzen 5 5600G, 32 GB RAM, Integrated Radeon) |
| T2 | Rendering pipeline and iOS support | Readability (§K.1) and performance on iPhone 12 Pro depend on the pipeline | Must keep a pigeon readable at 30m (PROPOSED — AWAITING USER APPROVAL range) and must fit the map's prop/polygon budget (see §I.9) |
| T3 | Multiplayer networking model and authoritative server design | Score validation (§L.2), latency tolerance to 150ms (§L.3), and identity-hiding (§L.4) are server requirements | The server must validate every elimination/score; clients must never receive hidden human identities; shots must be validated at fire moment with reconciliation |
| T4 | Backend services, matchmaking, identity, persistence, telemetry | Lobby (§J.3), XP/levels (§M.3), reporting (§L.6), and disconnect handling (§L.5) need backend services | Matchmaking must fill 4–8 humans — PROPOSED — AWAITING USER APPROVAL — or start at 4; XP and reports must persist beyond one match |
| T5 | NPC AI approach and synchronisation | NPC behaviour (§I.7, Part 2 §G) must be believable and consistent across clients | NPC state must be consistent for all players (server-simulated or server-validated — Phase 2/5/6 choice); NPCs must never get stuck routinely |
| T6 | Physics, animation, and navigation approach | Movement (walk/run/flight/perch), collisions, and gap crossings (§I.6) need physics and navigation | Flight, gliding, landing, and auto-glide-back (§I.8) must be deterministic enough for server validation |
| T7 | Asset creation / import pipeline | Pigeon model, animations (§K.2), and map props (§I) must get into the engine with licences recorded | glTF or the engine's native import — Phase 2 choice; every asset's source/licence must be recorded (§K.6) |
| T8 | Audio pipeline and spatial audio support | Distance attenuation and directional coos (§K.4) need engine audio support | Must support per-source attenuation to 30m (PROPOSED — AWAITING USER APPROVAL) and occlusion/muffling as a design intent |
| T9 | Build, signing, device testing, CI, source control, backups, release workflow | The iOS build/signing path (Phase 0 §4) must be executable, not just documented | Must produce a signed build via macOS/Xcode; must keep project files in version control under `~/workspace` (which persists across VM replacements — Phase 0 §6.1) |
| T10 | Hosting, operational cost, scaling, security, anti-cheat | The game is online multiplayer; someone must run the server and pay for it | Cost must be stated before Phase 6; free-tier limits must be named; anti-cheat must implement §L.4 (no identity data to clients) |
| T11 | Windows vs. macOS development split | Greybox work happens on Linux/Windows; the iOS export needs a Mac | Phase 2 must state which steps happen where, and who (Muse or Masum) does each Mac step, given Mac ownership is unconfirmed |

### O.4 UX risks

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| U1 | **Touch controls are fiddly.** The virtual joystick drifts, the Aim button is hard to hold while dragging, or the Fly button is hit by accident | Players blame the controls, not their play; the game feels unfair | Floating joystick (§J.5), large touch targets (44pt minimum, 64pt for Aim/Seedshot — PROPOSED — AWAITING USER APPROVAL), hand-swap and joystick-size settings (§J.8), and a dedicated Phase 10 control-tuning pass on real iPhones |
| U2 | **Scope view disorients.** Entering/exiting scope view (2.5x — PROPOSED — AWAITING USER APPROVAL) too fast, or with a black flash, causes motion sickness or loss of position | Players avoid scoping, so the core mechanic is unused | 0.6s zoom transition (§K.2), no black flash, 0.3s re-entry delay (§J.5), and a scope sensitivity at 50% of normal look. Motion-sensitivity feedback is a Phase 10 test item |
| U3 | **HUD overload.** Score, timer, cooldown, streak, and buttons compete for attention on a small screen | Players miss the timer or fire while on cooldown | Glanceable layout (§J.1), one number per corner, cooldown shown on the button itself (radial), no minimap and no elimination feed in the MVP to reduce clutter |
| U4 | **Safe-area / Dynamic Island collisions.** A button or the timer sits under the Dynamic Island or the home indicator on some iPhone | Taps miss; the timer is unreadable | Safe-area-respecting layout (§J.8) tested on notched and Dynamic Island devices in Phase 10; no HUD element in the top-centre island zone |
| U5 | **Accessibility gaps.** Colour-only feedback, tiny text, or no haptics alternative excludes players | Part of the audience cannot play fairly | Shape + colour (not colour alone) by default, text-size settings, haptics toggle, and a mute/volume split (§J.8). Accessibility is in the MVP, not a post-launch patch |

### O.5 Scope risks

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| S1 | **Multiplayer is attempted too early.** Online play (Phase 6) is started before the greybox loop is proven (Phase 3) | Months spent on networking for a game whose core loop does not work | Phase order is enforced by the Master Plan: Phase 3 proves the loop on one machine first; online play is not claimed until real network tests prove it |
| S2 | **A second map or a second tool is added before the MVP is proven.** "Rooftop Row" plus a forest map, or Seedshot plus a second weapon, doubles the balance surface | Balance and testing explode; the MVP never ships | The MVP table (§N.2) is the scope control. A feature not in the table is not in the MVP. Forest/desert/island maps and extra tools are explicitly post-MVP (§N.3) |
| S3 | **Art polish precedes the greybox.** Time goes to final pigeon models and rooftop textures before movement and aiming work | A beautiful game that does not play | Development philosophy is APPROVED: greybox first, systems next, polish later. Phase 4 (pigeon character) follows Phase 3 (greybox), not the reverse |
| S4 | **The VM is replaced and setup is lost.** Phase 0 proved system packages do not survive a VM replacement (Blender was lost 24→25 Dec) | Days lost reinstalling; "it worked yesterday" confusion | Phase 2 must write a reproducible setup script and keep all project files under `~/workspace` (Phase 0 §6.1). No Phase 1 work depends on installed tools, so this risk does not affect the GDD |
| S5 | **iOS build access arrives late.** Mac/Xcode access (external dependency, Phase 0) is not resolved until Phase 10 | Device testing and TestFlight slip; the game is desktop-only for months | The design does not depend on iOS for Phases 1–9: the greybox and systems are tested on desktop first (Master Plan §5, Phase 3). The Mac question is a Phase 2 item (see §O.3, T11), not a reason to delay the GDD |

### O.6 Unresolved decisions (UD-1–UD-8) — corrected cross-references

Each decision below is cross-referenced to the Open Decisions document (`GDD-Open-Decisions.md`) by its **real** heading — not by number order. (Revision 2 correction: the old §O.6 mapped every UD to the wrong OD. The mapping is corrected here, not just renumbered.)

| # | Decision | GDD proposal (PROPOSED — AWAITING USER APPROVAL) | Open Decisions |
|---|---|---|---|
| UD-1 | Human player count: 4–8, recommended 6? Or fixed 6, or a wider range? | 4–8, recommended 6 (see §C.1). NPCs scale 24/30/36 | **OD-02 Human player count** — blocks Phase 2 |
| UD-2 | Match length: 5:00 + first-to-300? Or timer-only, or a different length/threshold? | 5:00, first to 300 or highest at timer (see §C.5) | **OD-04 Match duration + OD-07 Win threshold and streak bonus** — defer to greybox tuning |
| UD-3 | Scoring: +100 correct / −50 wrong? Or a different reward/penalty pair? | +100 / −50, streak +25 (see §H.1). Break-even guess rate: 1 correct per 2 wrong | **OD-05 Correct-elimination reward + OD-06 Wrong-target penalty** — defer to greybox tuning |
| UD-4 | Seedshot: the only MVP tool? Or multiple tools, or a different tool? | Seedshot only in the MVP (see §F) | **OD-08 Seedshot** — blocks Phase 2 |
| UD-5 | Disconnected pigeon: 30s grace with an un-targetable dormant pigeon, then removal? Or instant removal? | 30s grace, dormant pigeon cannot be eliminated, removed after 30s, no spectator rejoin (see §C.7, §L.5) | **OD-16 Disconnect behaviour** — blocks Phase 2 |
| UD-6 | Streak bonus +25: keep, change, or drop? | +25 per consecutive correct beyond the first (see §H.1) | **OD-07 Win threshold and streak bonus** — defer to greybox tuning |
| UD-7 | Fall damage: keep "none" in the MVP, or add it later? | No fall damage in the MVP (see §I.8) | **OD-19 Fall damage** — defer to Phase 7/10 |
| UD-8 | Minimap post-MVP: never, layout + own position only, or flock-density heat? | No minimap in the MVP (see §J.4) | **OD-20 Minimap (post-MVP)** — defer to post-MVP |

Decisions added in Revision 2 (no UD number — they are owned directly by the Open Decisions document): NPC respawn / repopulation (**OD-17**, blocks Phase 2); tie-break rule (**OD-18**, defer); the no-labels identity rule (**OD-21**, blocks Phase 2); score floor (**OD-22**, defer); Listen inclusion and placement (**OD-23**, blocks the inventory freeze); NPC/player cosmetic policy (**OD-24**, defer to Phase 4/6); match cancellation rules (**OD-25**, blocks Phase 2); reporting / moderation scope (**OD-26**, defer to Phase 6); respawn camping / spawn-point randomisation (**OD-27**, defer to playtesting).


### O.7 What this draft does NOT resolve (for the parent / Open Decisions document)

- The working title (Part 1, §A) — not decided here.
- The exact tie-break rule (Part 2, §C) — defined in §C.5 and covered by OD-18 (see GDD-Open-Decisions.md).
- The final engine, backend, hosting, and networking choices — Phase 2, not this GDD (see §O.3).
- Supported iPhone models and performance targets — Phase 2/10, not this GDD.
- Final art direction sign-off beyond the proposal in §K.1 — the user approves the direction when they approve the GDD.
- Any monetization price — no prices are set in this draft; the store is post-MVP (§M.5).

---

## Document control (this draft part)

| Item | Detail |
|---|---|
| Part | GDD Part 3 — Sections I–O |
| File | `~/workspace/pigeon-game/drafts/gdd-part3-I-O.md` |
| Phase | Phase 1 — GDD (In Progress, per user authorisation 25 Dec 2026 12:01) |
| Status | Draft for parent-agent assembly into `GDD-v1.0.md`. Not user-approved |
| Approved inputs preserved | Every human controls a pigeon; NPC pigeons coexist; identify and eliminate humans; correct = positive points; NPC = penalty; third-person movement + first-person/scope aiming; greybox first, systems next, polish later; iPhone-first touch controls |
| Proposals | Every proposed rule in this draft is labelled PROPOSED — AWAITING USER APPROVAL on first use; the five baseline proposals (4–8 players — PROPOSED — AWAITING USER APPROVAL; 5:00 matches — PROPOSED — AWAITING USER APPROVAL; +100 correct — PROPOSED — AWAITING USER APPROVAL; −50 wrong — PROPOSED — AWAITING USER APPROVAL; Seedshot — PROPOSED — AWAITING USER APPROVAL, 8s / 30m / 2.5x — PROPOSED — AWAITING USER APPROVAL) are labelled in every table and summary where the number is stated |
| No Phase 2 decisions | No engine, backend, server architecture, or hosting provider is selected in this draft |
| No installation / code | Documentation only. Nothing was installed, downloaded, coded, or built for this draft |
| Cross-references | Master Project Plan §§2–5, 7–9; Phase 0 audit §§1–4, 6; Progress Ledger 25 Dec 2026; GDD Parts 1–2 (identity, loop, match structure, identification, movement, aiming, NPC AI, scoring — parent agent); `GDD-Open-Decisions.md` (parent agent; UD-1–UD-8 map to OD-02, OD-04 + OD-07, OD-05 + OD-06, OD-08, OD-16, OD-07, OD-19, OD-20 respectively (see §O.6)) |
