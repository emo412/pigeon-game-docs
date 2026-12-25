# GDD — Open Decisions Requiring User Approval

**Document:** `GDD-Open-Decisions.md`
**Date:** 25 December 2026 (Revision 3)
**Phase:** Phase 1 — Game Design Document (In Progress — awaiting user review and approval)
**Source of truth:** `Pigeon_Game_Master_Project_Plan_v1.md` (v1.0); companion document `GDD-v1.0.md`
**Status:** None of the decisions below is approved. Every one is a proposal for the user to approve, change, or reject. Approving the GDD means approving, changing, or explicitly deferring each decision here — silence on a decision does not approve it.

## How to read this document

- **APPROVED** — already fixed in the Master Project Plan §3. None of the decisions below is APPROVED.
- **PROPOSED — AWAITING USER APPROVAL** — a recommendation with a rationale. The user may approve it as written, pick a different option, or defer it.
- Each decision lists: the question, the GDD proposal, the alternatives considered, the recommendation, and what changes if a different option is chosen.
- Decisions marked **Blocks Phase 2** must be settled before architecture can be planned, because Phase 2 needs the rule to size the system. Decisions marked **Can defer** can be settled during greybox playtesting without rework.

---

## OD-01 — Working title

**Question:** What is the game called?
**GDD proposal (GDD §A):** "Coovert Ops" — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Coovert Ops (recommended) | Original; "coo" + "covert ops" says pigeon + spy in two words; searchable; no clash with *Pigeon Agents* | "Ops" may suggest a military shooter to some players |
| B. Pigeon Protocol | Clean, procedural, spy-like | Generic; several games use "Protocol" |
| C. Flock & Dagger | Evocative, memorable | "Dagger" implies a blade, which does not match the Seedshot pellet tool |
| D. Undercover Coo | Playful, clearly a pigeon game | Less serious; may read as a children's game |
| E. Rooftop Rooks | Alliterative, map-evocative | "Rooks" is also a chess piece and a crow; confusing |
**Recommendation:** A. Coovert Ops. It is the only option that is original, descriptive, and tonally right for a spy-flavoured social-deduction game.
**If a different option is chosen:** only the title, logo, and store text change. No gameplay rule changes.
**Blocks Phase 2?** No — can defer, but the bundle ID and store record will eventually need the final name.

## OD-02 — Human player count (baseline 1 of 5)

**Question:** How many human players per match?
**GDD proposal (GDD §C):** Minimum 4, recommended 6, maximum 8 — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. 4–8, recommended 6 (recommended) | 6 gives 5 opponents to track — enough suspicion, few enough to remember; 4 is the smallest viable social game; 8 is the reference game's cap and the most the map supports | Matchmaking is harder at the edges (4-player matches feel sparse, 8-player matches need 8 humans online) |
| B. Fixed 6 only | Simplest to balance and test | No flexibility for small friend groups or busy times |
| C. 2–8 | Lets duos play | Below 4 the game is a duel with a flock as decoration; suspicion collapses |
| D. 8–12 | Bigger, more chaotic matches | Map, performance, and identification all break at this scale in the MVP; needs a bigger map and more NPCs |
**Recommendation:** A. The range keeps the game playable for a small friend group and at full strength with 8.
**If a different option is chosen:** NPC counts (OD-03), map size, and matchmaking all rescale. A fixed count simplifies Phase 2; a larger cap forces a bigger map.
**Blocks Phase 2?** Yes — match size determines NPC counts, server load, and map budgets.

## OD-03 — NPC pigeon count (tied to OD-02)

**Question:** How many NPC pigeons per match?
**GDD proposal (GDD §§C, G):** 24 NPCs with 4 humans, 30 with 6, 36 with 8 — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Scale 24/30/36 (recommended) | Keeps the hiding ratio close to 1 human in 6–7 birds (1 in 7 at 4 players, 1 in 6 at 6, 1 in 5.5 at 8), so difficulty changes only slightly with lobby size | 44 total birds is the MVP performance ceiling the map is designed around |
| B. Fixed 30 NPCs | Simpler to implement and test | Humans become easier to find in 8-player matches (1 in 4.75) and harder in 4-player matches (1 in 8.5) |
| C. Fewer NPCs (12–16) | Lighter performance, easier to spot humans | Hiding becomes nearly impossible; the core fantasy collapses |
| D. More NPCs (48+) | Denser, more confusing flocks | Performance risk on iPhone 12 Pro; flocks become unreadable noise |
**Recommendation:** A. The ratio, not the raw count, is what makes the game fair.
**If a different option is chosen:** identification difficulty and iPhone performance both move. Fewer NPCs makes the game easier and faster; more makes it harder and heavier.
**Blocks Phase 2?** Yes — NPC count sizes AI, animation, and network state.

## OD-04 — Match duration (baseline 2 of 5)

**Question:** How long is a match?
**GDD proposal (GDD §C):** 5:00 match timer (plus 30s lobby, 15s spawn/intro) — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. 5:00 (recommended) | Long enough for suspicion to develop, short enough for a phone session; a 300-point win is reachable but not routine | Some matches will end on the timer rather than a win, which can feel anticlimactic |
| B. 3:00 | Faster sessions, more matches per sitting | Rushed; a single −50 penalty is disproportionately punishing; little time to adapt after a wrong shot |
| C. 8:00 | More time for patient play and comebacks | Matches drag; battery and attention costs rise; a dominant player can farm |
| D. No timer — first to 300 only | Every match ends with a winner | A cautious lobby could stall for a long time with no forced end |
**Recommendation:** A. 5:00 is the middle that lets both patient and aggressive styles win.
**If a different option is chosen:** scoring pace, streak value, and session length all shift. A shorter match needs a lower win threshold; a longer one needs more to do late in the match.
**Blocks Phase 2?** No — can defer to greybox tuning, but the win threshold (OD-07) is tied to it.

## OD-05 — Correct-elimination reward (baseline 3 of 5)

**Question:** How many points for correctly eliminating a human?
**GDD proposal (GDD §§B, H):** +100 points — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. +100 (recommended) | Round number; three in a row with streaks reaches the 300-point win (100+125+150=375), so a dominant player can close a match | With streaks, a good player can run away with a match quickly |
| B. +50 | Slower matches, more eliminations needed to win | Matches feel grindy; a single correct elimination feels unrewarding |
| C. +200 | Every correct elimination is a major event | One lucky shot decides too much; the win threshold must rise |
| D. Variable by distance / difficulty | Rewards harder shots | Adds complexity and arguments about what counts as "hard"; harder to explain in the HUD |
**Recommendation:** A. +100 with the streak bonus (OD-07) is simple, explainable, and ties cleanly to the win threshold.
**If a different option is chosen:** the win threshold and the wrong-target penalty must be rebalanced together — they are one system, not three independent numbers.
**Blocks Phase 2?** No — scoring values are data, not architecture, but they must be fixed before greybox balance testing.

## OD-06 — Wrong-target penalty (baseline 4 of 5)

**Question:** How many points for eliminating an NPC / innocent pigeon?
**GDD proposal (GDD §§B, H):** −50 points, streak reset — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. −50 + streak reset (recommended) | Half a correct elimination: punishing enough to make players think, not so punishing that one mistake ends a match; the streak reset is the real cost for a player on a run | Scores can go below zero in the MVP (no floor at zero — see GDD §H.1), so the penalty always bites, even at the bottom of the scoreboard |
| B. −100 (full reversal) | Maximum deterrent against shooting on suspicion | One mistake wipes out a correct elimination; players stop shooting entirely and the game stalls |
| C. −25 | Gentle; encourages shooting | Shooting every pigeon becomes a viable strategy — the identification game collapses |
| D. No points penalty, only a cooldown / reveal | Punishes by exposure, not score | Removes the score tension that makes the decision meaningful |
**Recommendation:** A. −50 is the middle that makes the shoot/don't-shoot decision the game.
**If a different option is chosen:** the risk/reward of every shot changes. A harsher penalty favours patient players; a lighter one favours aggressive players.
**Blocks Phase 2?** No — scoring values are data, but they must be fixed before greybox balance testing.

## OD-07 — Win threshold and streak bonus

**Question:** How does a match end early, and are streaks rewarded?
**GDD proposal (GDD §§C, H):** First to 300 points wins, or highest score at the 5:00 timer; streak bonus +25 per consecutive correct elimination beyond the first (2nd +125, 3rd +150, no cap in MVP) — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. 300 + streak as proposed (recommended) | A player who correctly identifies three in a row (375) can close a match; streaks reward judgement, not luck | A dominant player can end matches early; a player who is behind has little comeback mechanic |
| B. No early win — timer only | Every match lasts the full 5:00 | A runaway leader cannot be stopped; the last minute can feel pointless |
| C. Higher threshold (500) | Longer, more competitive matches | Matches almost always end on the timer; the threshold becomes decoration |
| D. No streak bonus | Flatter scoring; every elimination is worth the same | Removes the reward for sustained good judgement; a lucky single shot is worth as much as a careful run |
**Recommendation:** A. The streak bonus is the game's way of saying "you read the flock correctly, repeatedly" — and it is small enough (+25) not to dominate the +100 base.
**If a different option is chosen:** match length and comeback dynamics change. Removing the streak makes the game flatter; raising the threshold makes timer endings the norm.
**Blocks Phase 2?** No — can defer to greybox tuning.

## OD-08 — MVP elimination tool: Seedshot (baseline 5 of 5)

**Question:** What is the MVP elimination tool, and how does it behave?
**GDD proposal (GDD §F, complete definition):** "Seedshot" pellet launcher — 1 shot per 8s cooldown, range 30m, scope 2.5x zoom with 0.6s scope-in, hipfire spread 8°, scoped spread 1.5°, no ammo limit, no firing while flying/gliding/scurrying, movement while scoped 1.0 m/s, scope glint 0.5s, no aim assist in MVP — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Seedshot as specified (recommended) | One tool, one decision: the game is about identification, not loadouts; the 8s cooldown makes every shot a commitment; the range cap forces players to close distance and take risks | A single tool can feel thin to players expecting a weapon variety; the 8s cooldown can feel slow to action-oriented players |
| B. Multiple tools (e.g. short-range peck + long-range scope) | More variety, more loadout expression | Splits balance in two, doubles the tuning work, and lets players avoid the identification game by picking the easy tool |
| C. Melee / peck elimination | Thematic (pigeons peck) | Forces close range, which makes stealth nearly impossible and turns the game into a chase |
| D. Shorter cooldown (3–4s) | Faster, more action | Players shoot on every suspicion; the −50 penalty stops deterring and the identification game collapses |
| E. Longer range (50m+) | Lets skilled players snipe across the map | Cross-map sniping dominates; cover and closing distance stop mattering |
**Recommendation:** A. One tool, deliberately slow, is what makes the game a deduction game instead of a shooter with pigeons in it.
**If a different option is chosen:** the whole balance model moves. A faster or longer-range tool needs a harsher penalty or a smaller map; multiple tools need a loadout and economy system the MVP does not have.
**Blocks Phase 2?** Yes — the tool's behaviour (raycast, cooldown, scope) is what Phase 3 implements first, and Phase 2 must know its data model.

## OD-09 — Respawn, spawn grace, and no permanent elimination

**Question:** What happens when a human pigeon is eliminated?
**GDD proposal (GDD §§B, C):** Respawn after 5s at a random spawn point; 3s spawn grace (cannot be eliminated, cannot eliminate); no permanent elimination in MVP — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Respawn 5s + grace 3s (recommended) | Nobody sits out a match they joined; the 5s delay + 3s grace is 8s out of action — punishment without banishment; grace stops spawn-camping | Being eliminated has no lasting cost, so there is no tension about survival — only about score |
| B. Permanent elimination (last-pigeon-standing) | High tension; every elimination matters | Eliminated players watch the rest of a 5-minute match; the lobby empties; needs a spectator mode the MVP does not have |
| C. Longer respawn (15s) | Elimination feels more costly | Players spend a quarter of the match waiting; frustration rises |
| D. No spawn grace | Simpler; spawn-camping is a "skill" | A shooter can farm the same spawn point; new players quit |
**Recommendation:** A for the MVP. Last-pigeon-standing is a strong post-MVP mode (see MVP-Scope.md), not the first mode.
**If a different option is chosen:** match flow, spectator needs, and player retention all change. Permanent elimination requires the spectator mode that OD-11 defers.
**Blocks Phase 2?** No — can defer, but the respawn rule shapes the match state machine.

## OD-10 — Match start, lobby, and bot backfill

**Question:** When does a match start, and what happens if there are too few humans?
**GDD proposal (GDD §C):** 30s lobby; match starts only with 4+ humans; one 30s extension, then cancel — no bot backfill in MVP — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. 4+ humans or cancel (recommended) | Honest multiplayer: every opponent is a real person; no fake humans to discover and feel cheated by | Lobbies can fail at quiet times; players wait and get nothing |
| B. Bot backfill (human-mimicking bots fill empty slots) | Matches always start | Bots that mimic humans are the hardest AI in the game to build; players who discover they were hunting bots will feel the game lied to them |
| C. Start with 2–3 humans | Matches start more often | Below 4 the social game collapses (see OD-02) |
| D. Longer lobby (60–90s) | More time to fill | Players wait longer; the lobby feels dead |
**Recommendation:** A. A cancelled lobby is honest; a bot-filled lobby is a deception the game's own theme makes worse.
**If a different option is chosen:** bot backfill would become the largest AI work item in the project and would need its own design. Starting with fewer humans weakens the core loop.
**Blocks Phase 2?** Yes — matchmaking and lobby flow are Phase 2/6 architecture.

## OD-11 — Spectator mode

**Question:** Do eliminated or waiting players spectate?
**GDD proposal (GDD §C):** No spectator mode in MVP; eliminated players see a 5s death-cam, then respawn — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. No spectator in MVP (recommended) | Nothing to spectate — elimination is temporary (OD-09); the death-cam gives the victim the shooter's identity without a free roaming camera | Players cannot watch friends play after joining late |
| B. Full spectator mode | Lets late joiners and eliminated players watch | Needs camera, UI, and anti-scouting rules (a spectator could call out human locations); significant work for a mode the MVP does not need |
| C. Spectate after match end only | Simple results viewing | Barely a feature; the results screen already covers it |
**Recommendation:** A. Spectator mode belongs with last-pigeon-standing (post-MVP), when elimination is permanent and there is something to watch.
**If a different option is chosen:** spectator cameras and anti-scouting become Phase 6 work.
**Blocks Phase 2?** No — can defer to post-MVP.

## OD-12 — Listen cue limits

**Question:** How powerful is the Listen observation tool?
**GDD proposal (GDD §D):** Hold max 3s, 5s cooldown, direction-only indicator, cannot move while listening — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. 3s hold / 5s cooldown / direction-only (recommended) | A check, not a radar: useful for confirming a suspicion behind cover, useless as a permanent wall-hack | Players may find it weak and ignore it; its value only shows with experience |
| B. Unlimited Listen | Simpler to explain | Becomes a permanent radar; the identification game collapses into following the indicator |
| C. No Listen tool (scope only) | Purest observation game | Players have no way to check behind cover; the game becomes scope-only |
| D. Listen shows distance too | More informative | Approaches a radar; the direction-only limit is what keeps it a clue rather than an answer |
**Recommendation:** A. The limit is the design — without it, Listen is a wall-hack.
**If a different option is chosen:** identification difficulty moves sharply. Unlimited Listen makes the game easier; no Listen makes it harder and more scope-dependent.
**Blocks Phase 2?** No — can defer to greybox tuning.

## OD-13 — Age rating and target audience

**Question:** Who is the game for, and what age rating should it target?
**GDD proposal (GDD §A):** Ages 13+, casual-competitive, iPhone-first — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. 13+ (recommended) | Matches the social-deduction audience; old enough for online multiplayer with reporting/moderation; young enough for a broad iPhone audience | Under-13 players are excluded; App Store age-rating questionnaire must be answered carefully |
| B. Everyone / 9+ | Widest audience | Online multiplayer, reporting, and chat-adjacent features complicate a younger rating; moderation burden rises |
| C. 17+ | Fewer content restrictions | Shrinks the audience sharply for a light-hearted pigeon game |
**Recommendation:** A. 13+ fits the game's tone (playful, non-graphic — eliminations are feather poofs, not violence) and its online features.
**If a different option is chosen:** the App Store age rating, moderation design, and any chat/communication features must be re-scoped.
**Blocks Phase 2?** No — but it must be settled before store submission (Phase 11).

## OD-14 — Monetization in the MVP

**Question:** Does the MVP include any purchases?
**GDD proposal (GDD §M):** No monetization in the MVP; 3 free starter feather tints only; cosmetics-only purchases post-MVP — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. No monetization in MVP (recommended) | Keeps the MVP focused on proving the loop; no store, payment, or receipt work in the first build; no pay-to-win risk | No revenue from early players; cosmetics must be built later |
| B. Cosmetics store in MVP | Early revenue and progression hooks | Store, payment, and App Store review work lands in the MVP and delays the playable game |
| C. Ads in MVP | Revenue without a store | Ads interrupting matches damage the experience and the game's reputation; App Store and privacy work increases |
**Recommendation:** A. Prove the game is fun before asking anyone to pay for how their pigeon looks.
**If a different option is chosen:** store/payment work enters Phase 2/3 scope and the App Store review surface grows.
**Blocks Phase 2?** Yes, in the negative sense — Phase 2 must know the MVP has no store, so it does not build one.

## OD-15 — Map: "Rooftop Row" as the first map

**Question:** Is "Rooftop Row" the MVP map?
**GDD proposal (GDD §I):** "Rooftop Row", 70m × 50m, 3 rooftops + street level, 8 spawn points, 4 seed-pile zones, 12+ perch points, sightlines capped at 30m — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Rooftop Row as specified (recommended) | One readable urban space; sightline cap matches Seedshot range so no position dominates; enough cover every 8–10m; buildable as a greybox first | A single map can feel repetitive over many matches; variety must come from player behaviour, not geography, until map 2 |
| B. Larger map (100m+) | More room, more routes | Sightlines exceed Seedshot range, so parts of the map become dead space; performance and navigation costs rise |
| C. Smaller map (40m) | Tighter, faster matches | Nowhere to hide; identification becomes trivial; flight becomes pointless |
| D. Different first map (e.g. park / forest first) | Visual variety | Forest/desert/island are post-MVP families for a reason — rooftops give the clearest sightlines and perches for the first test of the loop |
**Recommendation:** A. Rooftop Row is designed around the Seedshot's 30m range; changing the map means re-checking every sightline.
**If a different option is chosen:** map size, sightlines, spawn points, and NPC zones all need redesign. A larger map needs a longer-range tool or a different elimination rule.
**Blocks Phase 2?** Yes — the map's size and budgets shape the greybox and the performance targets.

---


## OD-16 — Disconnect behaviour (added in Revision 2)

**Question:** What happens to a disconnected player's pigeon?
**GDD proposal (GDD §§C.7, L.5):** 30s reconnect grace; the dormant pigeon cannot be eliminated (the server raycast ignores it — a shot at one counts as a miss, with no message); removed after 30s; marked "Left", score stands but cannot rank 1st; no backfill; no spectator rejoin — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. 30s grace, un-targetable dormant pigeon (recommended) | No feedback can reveal the bird belongs to a disconnected human, so identity never leaks; 30s covers most brief dropouts | A dormant bird is a free, unshootable obstacle for 30s; a player who disconnects deliberately avoids being eliminated |
| B. 10s hold, dormant pigeon eliminable for +100 | Harsh but consistent — a disconnected player gets no free shield | The +100 (or the 0/0 message) tells the shooter the bird was human, leaking identity; and a removed player rejoining as a spectator contradicts the no-spectator MVP rule |
| C. Instant removal on disconnect | Cleanest state machine; no dormant birds at all | A brief dropout ends a player's match; feels unfair on mobile connections |
| D. 60s grace | Most forgiving of mobile dropouts | Dormant birds pile up in a bad-connection match and the map fills with unshootable pigeons |
**Recommendation:** A. Identity protection is the game's core rule — no scoring convenience is worth leaking it.
**If a different option is chosen:** the match state machine, server validation, and scoring all change. Option B also needs the spectator rule (OD-11) reopened.
**Blocks Phase 2?** Yes — the match state machine and server validation cannot be designed while the dormant-pigeon rule is undecided.

## OD-17 — NPC respawn / repopulation (added in Revision 2)

**Question:** When an NPC is eliminated, is it replaced?
**GDD proposal (GDD §G.8):** Yes — a replacement NPC wanders in from off-map after ~10s and joins the nearest flock, capped at the starting count (24/30/36) — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Replacement after ~10s (recommended) | The NPC population and hiding ratio stay constant all match; the "at least 2 NPCs per pile" rule stays enforceable | Needs an NPC spawner; a replacement arriving visibly from off-map can itself be watched |
| B. No replacement — the flock thins | Simplest to implement; no spawner needed | Hiding gets progressively harder as NPCs are eliminated; the ratio decays and the pile-minimum rule becomes unenforceable |
| C. Instant respawn at a random pile | Keeps the count constant with no arrival delay | A bird teleporting into a pile is visibly wrong and itself a tell |
**Recommendation:** A. A constant NPC population is what the ratio claims in §C.1 assume.
**If a different option is chosen:** the hiding ratio becomes a decaying resource (B) or the flock gains a visible teleport tell (C).
**Blocks Phase 2?** Yes — decides whether NPC count is constant (needs a spawner) or depleting; affects AI and network state.

## OD-18 — Tie-break rule (added in Revision 2)

**Question:** How are ties broken at the timer?
**GDD proposal (GDD §C.5):** Most correct eliminations → fewest wrong eliminations → earliest last correct elimination → shared win if still tied — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Proposed order (recommended) | Deterministic, immediate, rewards finding humans over avoiding mistakes, then rewards reaching the score first | The "earliest last correct" step is subtle and needs explaining on the results screen |
| B. Shared win on any tie | Simplest; nobody loses on a technicality | More shared wins; less decisive endings |
| C. Sudden death / overtime | Dramatic endings | Extends matches unpredictably; contradicts the 5:00 session design |
**Recommendation:** A. It is already fully specified in §C.5; approving it is a review act.
**If a different option is chosen:** the results/ranking system changes, but no architecture changes.
**Blocks Phase 2?** No — defer to GDD review / Phase 3.

## OD-19 — Fall damage (added in Revision 2)

**Question:** Does falling from a rooftop hurt?
**GDD proposal (GDD §I.8):** No fall damage in the MVP — falling costs time, not health — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. No fall damage (recommended) | Keeps flight free and fearless; the only removal is elimination | Rooftop-to-street drops have no cost, so vertical movement is free |
| B. Points loss on a hard landing | Falling has a cost without ending the match | Adds a scoring rule for an accident, which can feel unfair |
| C. Forced respawn on a hard fall | Falling is a real risk | Harsh for new players learning flight |
| D. Hard-landing stun (brief) | A soft cost — a stunned pigeon is an easy target | Adds a state and a tuning knob the MVP does not need |
**Recommendation:** A for the MVP. Revisit after the flight loop is proven.
**If a different option is chosen:** map/vertical design and the landing-recovery rule change.
**Blocks Phase 2?** No — defer to Phase 7/10.

## OD-20 — Minimap, post-MVP (added in Revision 2)

**Question:** If a minimap is ever added, what may it show?
**GDD proposal (GDD §J.4):** No minimap in the MVP. Post-MVP options are undecided — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Never add one | Observation stays purely by looking, which is the game's core skill | No navigation aid for new players on a bigger map |
| B. Layout + own position only | Helps navigation without showing any other bird | Still a screen element that competes for attention |
| C. Flock-density heat | Shows where the action is | Heat can leak human locations if humans cluster — it must pass the §L.4 identity test first |
**Recommendation:** Decide later; the MVP needs none of these. If a minimap is ever proposed, option B is the safest starting point.
**If a different option is chosen:** the identity test in §L.4 must be applied to whatever it shows.
**Blocks Phase 2?** No — defer to post-MVP.

## OD-21 — No-labels / no-outlines identity rule (added in Revision 2)

**Question:** Confirm that no name tags, coloured outlines, or icons appear over human pigeons in the MVP?
**GDD proposal (GDD §D.1):** None — no name tags, no coloured outlines, no icons over human pigeons — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. No labels (recommended) | The single most consequential identification decision; any label would make the game trivial | New players get no help telling birds apart — that is the game, but it is a hard first match |
| B. Name tags over humans | Easiest to understand | Destroys the game entirely — there would be nothing to deduce |
| C. Outlines visible only to the shooter while scoped | Helps aiming | Leaks identity to exactly the player who benefits most from it |
**Recommendation:** A. Without it, §L.4 (clients never receive identity data) has no basis.
**If a different option is chosen:** the networking model and the whole identification game change.
**Blocks Phase 2?** Yes — determines what identity data clients may ever receive.

## OD-22 — Score floor (added in Revision 2)

**Question:** Can a match score go below zero?
**GDD proposal (GDD §H.1):** Yes — no floor at zero; a reckless player can finish with a negative score — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. No floor (recommended) | The −50 penalty always bites, even at the bottom of the scoreboard; reckless shooting is visibly punished | A new player can finish deep in negative numbers, which feels bad |
| B. Floor at 0 | Nobody finishes negative; friendlier to new players | The penalty is toothless at 0 — a player at 0 can shoot freely with nothing to lose |
**Recommendation:** A. The penalty is the game's main deterrent; a floor would switch it off exactly where it matters most.
**If a different option is chosen:** scoring implementation and the OD-06 reasoning change together.
**Blocks Phase 2?** No — defer to greybox tuning, but the OD-06 vs §H contradiction must be resolved first (it is: no floor).

## OD-23 — Listen: inclusion and placement (added in Revision 2)

**Question:** Is Listen in the MVP, and where is its control?
**GDD proposal (GDD §D.5):** Yes — LISTEN button on the left edge above the joystick; hold max 3s, 5s cooldown, direction-only arc toward the nearest cooing bird; ground/perched only — **PROPOSED — AWAITING USER APPROVAL**. **Online version only (§N.2 row 24) — no LISTEN button in the prototype HUD.**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Include as defined (recommended) | A check for confirming a suspicion behind cover, not a radar; the limits are the design | Players may find it weak and ignore it until they learn its value |
| B. Defer Listen to post-MVP entirely | Simplest MVP; identification is scope-only | Players have no way to check behind cover; the game becomes scope-only |
| C. Include without the arc (audio only) | No off-screen indicator at all | Harder to use; direction by ear alone is vague on phone speakers |
**Recommendation:** A. The button position and HUD display are UI tuning, but the inventory must agree Listen is in the MVP before Phase 3 scope is frozen.
**If a different option is chosen:** §D.5, §J.4/§J.5, and §N.2 must all change together — Listen cannot be half-defined.
**Blocks Phase 2?** No for architecture; yes for the inventory freeze — §N.2 and MVP-Scope must agree before Phase 3.

## OD-24 — NPC / player cosmetic policy (added in Revision 2)

**Question:** Do NPC pigeons wear the same cosmetics as players?
**GDD proposal (GDD §§G.8, M.2):** Yes — NPCs draw from the same cosmetic pool at the same rates (same 3 starter tints; post-MVP the same hats and trails) — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Same pool, same rates (recommended) | No cosmetic can identify a human; self-expression works in-match | NPC dressing needs a cosmetic assignment system at match start |
| B. Cosmetics hidden in-match (default pigeon only) | Guarantees no cosmetic tell, with no NPC dressing work | Players cannot see their own cosmetic in the match they bought it for; cosmetics are results-screen only |
| C. Humans-only cosmetics | Cheapest to implement | A hat or tint becomes a guaranteed human tell — rejected; it breaks the identification game |
**Recommendation:** A. It preserves self-expression in-match without leaking identity.
**If a different option is chosen:** the cosmetic system and the NPC dressing system change together.
**Blocks Phase 2?** No — defer to Phase 4/6; must be decided before the 3 free tints ship in the online version.

## OD-25 — Match cancellation rules (added in Revision 2)

**Question:** When is a match cancelled?
**GDD proposal (GDD §§C.2, C.5, C.7):** Cancel if humans drop below 4 during the 15s intro; never cancel a match in progress — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Cancel in intro only (recommended) | A match that starts is a match that finishes; nobody's time is wasted by a mid-match cancellation | A 2-player match can still happen if players disconnect during the intro after the minimum was met |
| B. Never cancel, even in the intro | Simplest lifecycle; a 2-player match still plays | Below 4 the social game collapses — a duel with a flock as decoration |
| C. Cancel mid-match if humans drop below 4 | Keeps every match at viable size | Punishes the players who stayed by ending their match |
**Recommendation:** A.
**If a different option is chosen:** the match lifecycle state machine changes.
**Blocks Phase 2?** Yes — the match lifecycle is Phase 2 architecture.

## OD-26 — Reporting / moderation scope (added in Revision 2)

**Question:** What reporting exists in the MVP?
**GDD proposal (GDD §L.6):** Post-match report button only, 3 categories (cheating/exploiting, harassment/abusive behaviour, inappropriate name/content); mute/block stays post-MVP — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Post-match only, 3 categories (recommended) | Reporting cannot be used to harass a player mid-match; the categories cover what the MVP can actually observe | In-match abuse has no in-match remedy (there is no in-match chat to abuse with, so the gap is small) |
| B. In-match reporting | Faster response to abuse | A report button mid-match can itself be used to harass or distract |
| C. No reporting in the MVP | Smallest scope | No moderation signal at all from the first online matches |
**Recommendation:** A.
**If a different option is chosen:** the telemetry/logging Phase 2/6 must build changes.
**Blocks Phase 2?** No — defer to Phase 6; Phase 2 only needs to know reports exist and are logged.

## OD-27 — Respawn camping / spawn-point randomisation (added in Revision 2)

**Question:** If spawn camping persists, do spawn points randomise per match?
**GDD proposal (GDD §§C.4, I.1):** Random spawn assignment excluding the death point; per-match spawn-point randomisation is a post-MVP tuning option if camping persists — **PROPOSED — AWAITING USER APPROVAL**
**Options:**
| Option | Rationale | Downside |
|---|---|---|
| A. Random assignment, fixed points (recommended) | The death-point exclusion already stops the simplest camping; fixed points keep the map learnable | A determined camper can still learn the 8 points |
| B. Per-match randomisation now | Camping becomes nearly impossible | The map is less learnable; spawn-point design work moves into the MVP |
| C. Fixed spawn points, no exclusion | Simplest | A shooter can wait at a known respawn point and farm the same player |
**Recommendation:** A for the MVP; revisit B in playtesting if camping is reported.
**If a different option is chosen:** spawn design (§I.4: no sightline may cross a spawn point) must be re-checked.
**Blocks Phase 2?** No — defer to playtesting.

## Decisions that are NOT open (already approved — do not re-decide here)

- Every human participant controls a pigeon. (APPROVED — Master Plan §3)
- AI-controlled NPC pigeons coexist with human-controlled pigeons. (APPROVED)
- Players identify and eliminate human-controlled pigeons. (APPROVED)
- Correct elimination earns positive points; NPC elimination incurs a penalty. (APPROVED)
- Third-person movement camera; first-person/scope camera while aiming. (APPROVED)
- Greybox first, systems next, polish later; one phase at a time with user approval. (APPROVED)
- Phase order: Phase 0 → Phase 1 → Phase 2 → Phase 3. (APPROVED)

## What approval of this document means

Approving the GDD means, for each OD-01–OD-27 below, the user has approved the proposal as written, chosen a different option (to be recorded in the Decision Log), or explicitly deferred the decision with a named phase for revisiting it. No decision is approved by silence. The five baseline proposals (OD-02, OD-04, OD-05, OD-06, OD-08) remain **PROPOSED — AWAITING USER APPROVAL** until the user approves them here, by name, in the GDD review.
