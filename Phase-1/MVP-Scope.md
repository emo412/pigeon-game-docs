# MVP Scope — Pigeon Multiplayer Game

**Document:** `MVP-Scope.md`
**Date:** 25 December 2026 (Revision 3)
**Phase:** Phase 1 — Game Design Document (In Progress — awaiting user review and approval)
**Companion documents:** `GDD-v1.0.md` (complete design, §N.2), `GDD-Open-Decisions.md` (decisions OD-01–OD-27)
**Source of truth:** `Pigeon_Game_Master_Project_Plan_v1.md` (v1.0)

## How to read the classifications

| Classification | Meaning |
|---|---|
| **Essential for first playable prototype** | Needed for the Phase 3 greybox to prove the core loop on one machine. Without it, the loop cannot be tested at all. |
| **Essential for first online playable version** | Needed for the first version real players can play together online. The prototype works without it, but the game is not a multiplayer game without it. |
| **Post-MVP** | Designed in the GDD, deliberately deferred. Built only after the online playable version works and is approved. |
| **Optional / future** | An idea recorded so it is not lost. No commitment to build it; it needs its own decision if it is ever proposed. |

**One identical inventory.** This document and GDD §N.2 contain the **same** 37 rows, with the same numbers, names, and classifications: 36 MVP features (18 prototype + 18 online) plus 1 post-MVP row (cosmetic store). (Revision 2 correction: the old MVP-Scope had 35 rows and GDD §N.2 had 32, with different contents — Listen, scope glint, touch controls, and latency were each missing from one of them, and three rows had different classifications. Both tables are now rebuilt from this one inventory.)

Every feature carrying a proposed number is labelled **PROPOSED — AWAITING USER APPROVAL**. The five baseline proposals — 4–8 human players, 5-minute matches, +100 correct elimination, −50 NPC elimination, Seedshot as the MVP tool — are proposals only, never approved, in this document as in the GDD.

## MVP feature inventory (37 rows — identical to GDD §N.2)

### Essential for first playable prototype (18 rows)

| # | Feature | Notes / GDD reference |
|---|---|---|
| 1 | Third-person pigeon movement — walk 2.2 / scurry 3.8 m/s at full joystick deflection — PROPOSED — AWAITING USER APPROVAL | APPROVED camera: third-person during movement. Left virtual joystick (§J.5) |
| 2 | First-person/scope aiming (2.5x — PROPOSED — AWAITING USER APPROVAL) | APPROVED camera: first-person/scope while aiming. Hold Aim, drag to look (§J.5); movement capped at 1.0 m/s while scoped (§F.2.4) |
| 3 | Flight: takeoff via Fly button after 1s run-up (or instant from perch), hold-to-fly, release-to-glide/land (7 m/s, 6s stamina — PROPOSED — AWAITING USER APPROVAL) | Fly button only — no double-tap joystick takeoff (§J.5). One canonical state machine in GDD §E.3 (transitions 1–11) |
| 4 | Perching (12+ perch points — PROPOSED — AWAITING USER APPROVAL) | Perch state, look-around (§I.5, §K.2) |
| 5 | Peck interaction near seed piles (context Peck button; tap = one peck, repeated taps chain into a 2–6s / 3–8-peck bout) | The blending action (§J.5). No points, no cooldown |
| 6 | Correct elimination +100 — PROPOSED — AWAITING USER APPROVAL | Score shown top-centre (§J.4) |
| 7 | Wrong NPC elimination −50 — PROPOSED — AWAITING USER APPROVAL (streak resets) | Score shown top-centre (§J.4) |
| 8 | Match timer 5:00 — PROPOSED — AWAITING USER APPROVAL; first to 300 or highest at timer — PROPOSED — AWAITING USER APPROVAL; tie-break most correct → fewest wrong → earliest last correct (OD-18) | §C.5 |
| 9 | Respawn (5s — PROPOSED — AWAITING USER APPROVAL) + spawn grace (3s — PROPOSED — AWAITING USER APPROVAL) | §C.4, §F.6 |
| 10 | NPC pigeons — greybox behaviour (Idle, Peck/Forage, Wander, Perch + Startled/Scatter on foot) | Phase 3 placeholder NPC; full 8-state AI is Phase 5 (§G.2). Prototype may start with fewer NPCs and scale up |
| 11 | NPC flocking (drift to seed pile / flock centre, 0.5–1.5m spacing) | §G.4; typical 4–12 pigeons per pile — PROPOSED — AWAITING USER APPROVAL |
| 12 | NPC reactions: scatter on elimination, alarm coo | §G.5 |
| 13 | MVP map "Rooftop Row" (70m × 50m, 3 rooftops + street, 8 spawns, 4 seed piles, 3 water points, 12+ perches — PROPOSED — AWAITING USER APPROVAL) | Map name, size, and counts are PROPOSED — AWAITING USER APPROVAL. Greybox first (Phase 3) (§I) |
| 14 | Sightline rule (no sightline > 30m — PROPOSED — AWAITING USER APPROVAL) + cover every 8–10m — PROPOSED — AWAITING USER APPROVAL + map boundaries (invisible walls + parapets, auto-glide back, no fall damage in MVP) | Checked in the greybox (§I.4, §I.8) |
| 15 | Touch controls: joystick, camera drag, Aim, Seedshot button, Fly button, Peck / Drink context buttons, Pause button | §J.5. One name per control (§J.1). Listen is online-only (row 24) — no LISTEN button in the prototype HUD |
| 16 | HUD: score top-centre, timer top-right, cooldown radial near Aim, streak indicator | Layout per §J.4. No minimap, no elimination feed in the MVP. The Listen cooldown display belongs to the online HUD (row 24) |
| 17 | Main menu + How to Play (3 screens) | §J.2 |
| 18 | Pigeon model + 12 placeholder animation states (Idle, Walk, Scurry, Turn, Peck, Takeoff, Flap, Glide, Land, Perch idle, Hit, Eliminated) | Greybox placeholders first (Phase 3); finished model + 4 further states (Drink, Scatter, Scope/Aim, Rest) in Phase 4 (§E.7). All original or properly licensed (§K.6) |

### Essential for first online playable version (18 rows)

| # | Feature | Notes / GDD reference |
|---|---|---|
| 19 | Seedshot elimination tool — PROPOSED — AWAITING USER APPROVAL (8s cooldown, 30m range, 2.5x scope, 0.6s scope-in, hipfire 8° / scoped 1.5°, no ammo, 0.3s re-entry delay) | The five baseline proposals: Seedshot is PROPOSED — AWAITING USER APPROVAL; its 8s cooldown, 30m range, and 2.5x scope are PROPOSED — AWAITING USER APPROVAL. The prototype tests aiming with a placeholder shot; the online version needs the real tool, cooldown, and range (§F) |
| 20 | Streak bonus +25 per consecutive correct elimination beyond the first — PROPOSED — AWAITING USER APPROVAL | §H.1. The prototype proves the loop with +100/−50 alone |
| 21 | Human players 4–8 (min 4, recommended 6, max 8 — PROPOSED — AWAITING USER APPROVAL) | The 4–8 player count is PROPOSED — AWAITING USER APPROVAL. Prototype may use 1 human + NPCs |
| 22 | NPC counts 24/30/36 — PROPOSED — AWAITING USER APPROVAL + NPC replacement (eliminated NPC replaced after ~10s, capped at starting count) | §C.1, §G.8 |
| 23 | NPC behavioural variation (personality seeds, ±20% jitter, deliberate imperfections) | §G.7; the 10-second test is the Phase 5 gate |
| 24 | Listen cue (LISTEN button, hold max 3s, 5s cooldown, direction-only arc toward the nearest cooing bird) — PROPOSED — AWAITING USER APPROVAL | §D.5, §J.4/§J.5. Online only — the LISTEN button and its cooldown radial appear in the online HUD, not the prototype HUD (rows 15–16) |
| 25 | Scope glint (0.5s on scope-in — PROPOSED — AWAITING USER APPROVAL) | §F.7 |
| 26 | Matchmaking lobby (queue, 30s countdown, one 30s extension, cancel if <4, no Ready button) | §C.2, §J.3; no bot backfill |
| 27 | Online match creation + joining | Design requirement; implementation Phase 2/6 |
| 28 | Server-validated hit detection and scores (client claims rejected) | §L.2. Design requirement; implementation Phase 2/6 |
| 29 | Latency tolerance to 150ms, fire-moment validation with reconciliation — PROPOSED — AWAITING USER APPROVAL | §L.3. Design requirement; implementation Phase 2/6 |
| 30 | Results screen (rank, score breakdown, correct/wrong, accuracy, XP) | §J.7. Correct +100 / wrong −50 in the breakdown are PROPOSED — AWAITING USER APPROVAL. Leavers cannot rank 1st (§C.7, §H.3) |
| 31 | Settings + accessibility (hand swap, joystick size, colour-blind shape+colour, text size, haptics, mute) | §J.8. Prototype may have a subset; the online version needs the full set |
| 32 | Sound: coos, flaps, footsteps, Seedshot, hit/miss, elimination, scoring, UI, ambience (all original/licensed) | Seedshot sounds are for the Seedshot tool — PROPOSED — AWAITING USER APPROVAL. Prototype may use placeholder tones; the online version needs the real set (§K.3) |
| 33 | Spatial audio: distance attenuation + directional coos | §K.4. Prototype may use plain stereo; the online version needs attenuation/direction |
| 34 | Post-match report button (3 categories) | §L.6. 3 categories are PROPOSED — AWAITING USER APPROVAL. Mute/block is post-MVP |
| 35 | XP + levels + 3 free starter tints (Grey-blue, Warm brown, Pale cream; no store, no purchases) | XP = match score, flat 100 XP per level (§H.4). Monetization is OUT of the MVP except these 3 free tints — PROPOSED — AWAITING USER APPROVAL (§M.5) |
| 36 | Disconnect / reconnect handling (30s grace, dormant pigeon un-targetable, removed after 30s, "Left" cannot rank 1st) | §C.7, §L.5. The 30s grace is PROPOSED — AWAITING USER APPROVAL |

### Post-MVP (1 row in the shared inventory)

| # | Feature | Notes / GDD reference |
|---|---|---|
| 37 | Cosmetic store (hats, trails, extra tints; cosmetics-only, never pay-to-win) | §M.2, §M.5. NPCs draw from the same cosmetic pool (§G.8) |

## Post-MVP (designed, deferred — reconciled with GDD §N.3)

- Minimap (post-MVP only; if added, must pass the §L.4 identity test — see OD-20).
- Anonymous elimination feed, no names (post-MVP; no elimination feed in the MVP).
- Parties, friends list, private lobbies.
- Ranked queue / seasons.
- Spectator mode / replays.
- Voice chat / in-match text chat.
- Music tracks.
- Store, paid cosmetics, currency, seasons (live-ops) — see row 37.
- Daily / weekly goals.
- Forest / desert / island-coastal maps.
- Bot backfill (never a silent substitute; only as an explicitly labelled practice mode, if ever).
- Mute / block players.
- Aim assist tuning (Phase 10 tuning question; no aim assist in the MVP).
- Fall damage (see OD-19).
- Assist scoring +25; win bonus +50 (GDD §H).
- Last-pigeon-standing mode with permanent elimination + spectator mode (GDD §§C, OD-09, OD-11).
- Full match replay recording (GDD §B — text recap only in MVP).
- Emotes, carrying, swimming, climbing, double-jump (GDD §E — future / not planned).
- Additional elimination tools / loadouts (GDD §F, OD-08 — only if the Seedshot-only MVP proves the loop and the user approves variety).

## Optional / future (recorded, no commitment)

- Cross-platform play beyond iPhone (would need its own phase and decision).
- User-created maps or map editor.
- Clan / flock (team) play.

## Phase scope — what Phase 3 proves, and what it does not build

**Phase 3 (greybox prototype) proves the core loop on one machine with placeholder art and a local match:** walk, scope, identify, shoot a placeholder shot, score +100/−50, respawn — with greybox pigeons, greybox NPCs, and a greybox Rooftop Row. The prototype set is rows 1–18 above.

**Phase 3 placeholder subsets are defined, not assumed:**
- **Animation:** Phase 3 uses the 12 placeholder states in row 18 (Idle, Walk, Scurry, Turn, Peck, Takeoff, Flap, Glide, Land, Perch idle, Hit, Eliminated). The finished pigeon model and the 4 further states (Drink, Scatter, Scope/Aim, Rest) are **Phase 4** work (§E.7). In Phase 3, Drink/Scatter/Scope/Rest use simple placeholder poses, not finished clips.
- **NPC AI:** Phase 3 uses the 5-state greybox NPC in row 10 (Idle, Peck/Forage, Wander, Perch + Startled/Scatter on foot). The full 8-state machine with Flee, Takeoff/Fly, Land, personality seeds, ±20% jitter, and the 10-second believability test is **Phase 5** work (§G.2, §G.7).
- **Online multiplayer:** implementation is **Phase 6** (design in Phase 2). No network code is written in Phase 3; the prototype is single-machine.

**Scope check:** the prototype needs rows 1–18 only. The first online playable version adds rows 19–36. Nothing in Post-MVP or Optional is needed to prove the game is fun. If any Post-MVP item is proposed for the MVP, it must be approved as a scope change, not slipped in silently.

## What is NOT in the MVP — explicitly excluded

- No minimap.
- No bot backfill.
- No spectator mode.
- No monetization, store, ads, or loot boxes.
- No aim assist or lock-on.
- No melee, traps, or area-effect elimination.
- No permanent elimination / last-pigeon-standing.
- No second map.
- No engine, backend, or hosting choice — those are Phase 2 decisions, not MVP features.
