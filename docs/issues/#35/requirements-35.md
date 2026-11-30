# Requirements - Issue #35: Battle Agent — Cyberpunk Beat 'em Up Prototype

| Field | Value |
|---|---|
| Issue | #35 |
| Working title | Battle Agent |
| Status | Final draft for review |
| Date | 2026-11-30 |
| Owner | Marcel Melzig |
| Scope type | Epic / playable prototype |
| Engine | Godot 4.x, GDScript |
| Platform | Windows desktop, keyboard/mouse and gamepad |

## 1. Business Goal

Deliver a playable prototype that proves the complete core loop of a cyberpunk beat 'em up with endless run-based progression:

> Start a run, fight through generated zones, grow stronger through levels, perks, weapons and implants, die to escalating opposition, keep persistent meta progress, and start again.

The prototype must feel like an old arcade sidescrolling beat 'em up while carrying Diablo-like in-run character growth. It is a proof of the loop, not a content-complete game. Placeholder art and sound are acceptable; the loop, combat feel, progression, scaling and replay motivation must be real.

Success means three playtesters can each complete a full run from the title screen to death and restart, understand why they died, and want to start another run.

## 2. Stakeholders

| Stakeholder | Interest |
|---|---|
| Project owner (Marcel Melzig) | Defines scope, accepts the prototype, decides whether production continues. |
| Player / playtester | Judges whether the loop is fun, readable and worth repeating. |
| Game design and balancing | Owns tuning values, scaling curves and content parameters. |
| Child issue owners (#36 to #44) | Implement combat, enemies, generation, bosses, progression, loot, meta, UI and balance. |
| Future presentation epic (#45) | Replaces placeholder visuals and audio with final pixel art, animation and sound. |

## 3. Scope / Out of Scope

### In Scope

- A complete end-to-end run: title screen, hub shop, loadout, generated zones, combat, leveling, loot, death and restart.
- 2D pixel-art presentation with classic beat 'em up depth lanes (left/right plus limited into/out-of-screen movement).
- Endless, seeded, branching zone runs with a typical duration of 20 to 30 minutes and an expected depth of 3 to 5 zones.
- Three cyberpunk zone themes with distinct palettes, props and one gameplay hazard each.
- Three to five arenas per zone, with a choice of one of two next arenas and a boss every third zone.
- Four enemy roles plus elite variants, fighting in waves of two to four within four-to-eight-enemy arenas.
- Two base bosses with scaled variants and modifiers for deeper boss tiers.
- Per-run, uncapped character levels with diminishing returns.
- Automatic stat growth plus a choice of one of three perks per level, with no duplicate offers and one free reroll.
- Melee weapons, two implant slots, four rarity tiers and arena loot drops.
- Persistent meta currency, an unlock shop, starting loadouts and small permanent boosts.
- Depth, kill and style-based scoring with a local high score.
- A single local save profile for meta progress and high score.
- Placeholder pixel-art visuals and placeholder sound effects; environmental storytelling only.
- Debug tooling for seeds, god mode, hitboxes and enemy spawning.
- A portable Windows build shared directly with playtesters.

### Out of Scope

- Final pixel art, animation, music or final-quality audio (owned by the later presentation epic, planned as #45).
- A story campaign, dialogue system, cutscenes, voice acting or named NPC quests.
- Multiple playable characters or character classes; the prototype has one muscle-man hero.
- Firearms, ammo, shooting or ranged player attacks.
- Multiplayer, online features, leaderboards, cloud saves, accounts or telemetry.
- Mobile, console or web builds.
- Localization; the prototype is English-only.
- Monetization, battle passes, microtransactions or live-service features.
- Control remapping, accessibility settings beyond readable combat states, and multiple difficulty levels.
- Saving or resuming an in-progress run.
- Mod support or user-generated content.
- Full content volume beyond the lean proof set defined in this document.
- Final balancing sign-off beyond the acceptance threshold in this issue.

## 4. Functional Requirements

### 4.1 Run and Session Flow

| ID | Requirement |
|---|---|
| FR-35-01 | The game shall start at a title screen and allow the player to reach the hub shop, choose a starting loadout and begin a run. |
| FR-35-02 | A run shall be endless and shall continue until the player dies; there is no victory state. |
| FR-35-03 | A typical run shall last 20 to 30 minutes and reach 3 to 5 zones before death when played at the target difficulty. |
| FR-35-04 | Each run shall use a randomly generated seed; developers shall be able to enter a seed to reproduce a run. |
| FR-35-05 | The current run's seed shall be available to developers for reproduction but shall not require a player-facing sharing UI. |
| FR-35-06 | Closing the game or quitting shall end the current run without saving it. Meta progress and the high score shall remain. |
| FR-35-07 | On player death, the run shall end, a defeat state shall be shown, and the player shall be able to start a new run from zone one with meta progress retained. |

### 4.2 Zone and Arena Structure

| ID | Requirement |
|---|---|
| FR-35-08 | Each zone shall contain three to five combat arenas assembled into a branching route. |
| FR-35-09 | After clearing an arena, the player shall choose one of two next arenas that differ in enemy composition, hazard or reward. |
| FR-35-10 | Arenas shall lock the player in until all enemies are defeated. |
| FR-35-11 | A typical arena shall contain four to eight enemies arriving in waves of two to four. |
| FR-35-12 | Clearing an arena shall open a safe room containing loot, pending level-up choices and the route choice. |
| FR-35-13 | The prototype shall contain three zone themes: neon slum, industrial district and corporate tower. |
| FR-35-14 | Each zone theme shall have a distinct palette, prop set and one gameplay hazard. |
| FR-35-15 | A boss shall appear every third zone, and deeper boss tiers shall reuse base bosses with scaled stats, modifiers or abilities. |

### 4.3 Enemies and Bosses

| ID | Requirement |
|---|---|
| FR-35-16 | The prototype shall contain four base enemy roles: brawler, ranged, heavy and agile. |
| FR-35-17 | Each base enemy role shall have one elite variant with more health, a modifier and improved loot. |
| FR-35-18 | The enemy roster shall mix human gang members and robots across the three themes. |
| FR-35-19 | The prototype shall contain two base bosses: one gang boss and one robot boss. |
| FR-35-20 | The third theme's boss encounter shall reuse one base boss with new modifiers and the theme's hazard. |
| FR-35-21 | Bosses shall be readable, telegraphed encounters that test the combat foundation rather than puzzle mechanics. |

### 4.4 Player Progression

| ID | Requirement | 
|---|---|
| FR-35-22 | The player shall earn experience from defeated enemies, arena clears, zone clears and boss defeats. |
| FR-35-23 | The player shall gain character levels during a run, with no hard level cap. |
| FR-35-24 | Each level shall grant automatic increases to core stats. |
| FR-35-25 | Each level shall also grant a choice of one of three perks drawn from the eligible perk pool. |
| FR-35-26 | Perk offers shall exclude already-owned perks and shall grant one free reroll per level-up. |
| FR-35-27 | Level-ups earned during an arena shall be queued and resolved in the following safe room, one after another. |
| FR-35-28 | The core stat model shall include health, damage, attack speed, move speed, critical chance and armor. |
| FR-35-29 | Experience requirements and stat gains shall diminish at high levels while remaining uncapped. |
| FR-35-30 | The prototype shall contain 20 perks across four categories: offense, defense, utility and cyberware. |
| FR-35-31 | Enemy stats shall scale from both player level and zone depth so that gear, perks and player skill still matter. |
| FR-35-32 | Scaling shall be tuned so an average player reaches 3 to 5 zones in a 20-to-30-minute run. |

### 4.5 Loot and Equipment

| ID | Requirement |
|---|---|
| FR-35-33 | The prototype shall contain six melee weapons and six implants. |
| FR-35-34 | Loot shall use four rarity tiers: common, uncommon, rare and legendary. |
| FR-35-35 | Each arena shall drop one to three items; bosses shall guarantee at least a rare item. |
| FR-35-36 | The player shall equip one melee weapon and two implants. |
| FR-35-37 | Higher-rarity items shall provide more or stronger modifiers than lower-rarity items. |
| FR-35-38 | Weapons and implants shall change combat behavior or derived stats, not only display names. |
| FR-35-39 | The safe room shall allow the player to compare and equip loot before choosing the next arena. |

### 4.6 Meta Progression and Persistence

| ID | Requirement |
|---|---|
| FR-35-40 | The player shall earn persistent meta currency during runs based on depth, kills, bosses and score. |
| FR-35-41 | The hub shop shall let the player spend meta currency on new starting weapons, implants, perk cards and small permanent boosts. |
| FR-35-42 | The player shall choose a starting loadout from unlocked weapons and implants before each run. |
| FR-35-43 | Meta currency, unlocks, permanent boosts and the local high score shall persist between launches. |
| FR-35-44 | The prototype shall support exactly one local save profile. |
| FR-35-45 | The prototype shall use a single difficulty setting; debug toggles are developer-only and not player-facing difficulty options. |

### 4.7 Scoring and Presentation

| ID | Requirement |
|---|---|
| FR-35-46 | The game shall compute a score from depth reached, enemies defeated and combat style. |
| FR-35-47 | The best score shall be stored locally and shown with the run result. |
| FR-35-48 | The prototype shall use placeholder 2D pixel-art visuals with the classic beat 'em up depth-lane presentation. |
| FR-35-49 | The prototype shall include placeholder sound effects for hits, blocks, pickups and UI, but no music requirement. |
| FR-35-50 | The setting shall be conveyed through environment, props and enemy factions; no dialogue or cutscenes are required. |
| FR-35-51 | Combat states shall remain readable from pose or animation, not colour alone. |

### 4.8 Tooling and Delivery

| ID | Requirement |
|---|---|
| FR-35-52 | The build shall include developer debug tools for seed entry, god mode, hitbox display and enemy spawn selection. |
| FR-35-53 | Debug tools shall not interfere with normal player controls or be presented as player content. |
| FR-35-54 | The prototype shall be delivered as a portable Windows build that runs without installation. |
| FR-35-55 | All combat, progression, drop and scaling values shall be data-driven or otherwise adjustable without redesign. |
| FR-35-56 | All gameplay actions shall be performable with keyboard/mouse and gamepad using default bindings. |

## 5. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-35-01 | The prototype shall run at 1920x1080 and maintain a stable 60 frames per second on a typical mid-range Windows desktop, without stutter during multi-enemy fights. |
| NFR-35-02 | Combat shall respond immediately to input, with no perceptible delay between command and action. |
| NFR-35-03 | A 30-minute session with repeated runs, deaths, restarts, loot and level-ups shall run without crashes, save corruption or blocking defects. |
| NFR-35-04 | The build shall run fully offline and shall collect no personal data or telemetry. |
| NFR-35-05 | Keyboard/mouse and gamepad shall both support all gameplay actions with default bindings. |
| NFR-35-06 | All visible text shall be in English. |
| NFR-35-07 | All placeholder visuals and sounds shall be replaceable without changing gameplay code or balancing data. |
| NFR-35-08 | Generated runs with the same seed shall produce the same zone graph, arena composition and loot rolls for testing purposes. |
| NFR-35-09 | Save data shall remain valid across normal game restarts and shall not block a new run if the run was abandoned. |
| NFR-35-10 | Combat, progression and scaling values shall remain adjustable so balancing can be tuned without redesign. |
| NFR-35-11 | The game shall remain readable at the target resolution with placeholder assets, including telegraphs, elites, hazards and boss attacks. |

## 6. User Stories

### US-35-01 - Start and grow a run

As a player, I want to pick a loadout, enter a generated zone and grow stronger during the run so that each attempt feels like a fresh build.

### US-35-02 - Fight through a zone

As a player, I want to clear readable arena fights and choose my route so that combat and risk-reward decisions stay interesting.

### US-35-03 - Build my character

As a player, I want levels, perks, weapons and implants to change how I fight so that I can pursue a build within a run.

### US-35-04 - Face escalating pressure

As a player, I want enemies and bosses to scale with my strength and depth so that the run eventually ends in a fair, understandable death.

### US-35-05 - Keep something after death

As a player, I want to earn persistent currency and unlock new options so that dying still moves me forward.

### US-35-06 - Start again quickly

As a player, I want defeat to be clear and the next run to start quickly so that I can immediately apply what I learned.

## 7. Acceptance Criteria

### 7.1 Core Loop

- [ ] AC-35-01: Given the game is launched, when the player starts a run, then they pass through the title screen, hub shop, loadout selection and into zone one without leaving the build.
- [ ] AC-35-02: Given a run is in progress, when the player dies, then the run ends, the defeat and run result are shown, meta currency and high score are retained, and a new run can start from zone one.
- [ ] AC-35-03: Given the player quits during a run and relaunches, then the run is gone but meta currency, unlocks and high score remain.
- [ ] AC-35-04: Given the target difficulty and an average playtester, when a run is played, then it lasts approximately 20 to 30 minutes and ends at roughly zone 3 to 5.

### 7.2 Generation and Structure

- [ ] AC-35-05: Given a run starts, when the zone is generated, then it contains three to five arenas on a branching route with a choice of one of two next arenas after each clear.
- [ ] AC-35-06: Given two runs use the same seed, when both are generated, then their zone graph, arena compositions and loot rolls match.
- [ ] AC-35-07: Given the player enters an arena, when enemies remain, then the arena stays locked; when all enemies are defeated, then the safe room opens.
- [ ] AC-35-08: Given a safe room opens, when the player uses it, then pending level-ups, loot comparison and the route choice are all available.
- [ ] AC-35-09: Given the player reaches the third, sixth and ninth zone, when each boss gate is reached, then a boss encounter appears with increasing tier and modifiers.
- [ ] AC-35-10: Given the player visits all three themes, when each is entered, then its palette, props and gameplay hazard are distinguishable.

### 7.3 Enemies and Combat Content

- [ ] AC-35-11: Given a normal arena, when enemies spawn, then brawler, ranged, heavy and agile roles can appear in waves of two to four, with four to eight enemies total.
- [ ] AC-35-12: Given an elite appears, when it is compared with its base role, then it has more health, at least one modifier and improved loot.
- [ ] AC-35-13: Given the two base bosses, when encountered, then their attacks are telegraphed and distinguishable from normal enemies.
- [ ] AC-35-14: Given the third theme boss, when it appears, then it uses a scaled base boss with theme-specific modifiers and hazard interaction.

### 7.4 Progression and Scaling

- [ ] AC-35-15: Given the player defeats enemies and clears arenas, zones or bosses, when experience is awarded, then the player gains levels during the run.
- [ ] AC-35-16: Given a level-up is earned, when it is resolved in the safe room, then core stats increase automatically and the player chooses one of three eligible perks with one free reroll.
- [ ] AC-35-17: Given several level-ups are earned in one arena, when the safe room opens, then every choice is queued and resolvable in sequence.
- [ ] AC-35-18: Given the player keeps leveling, when levels become high, then levels remain available while XP requirements rise and stat gains diminish.
- [ ] AC-35-19: Given the player levels up or reaches a deeper zone, when enemies spawn, then their stats scale from both player level and zone depth.
- [ ] AC-35-20: Given a run reaches its expected depth, when difficulty is assessed, then enemy scaling has produced a fair, understandable end rather than an abrupt wall.

### 7.5 Loot and Build

- [ ] AC-35-21: Given an arena is cleared, when loot drops, then one to three items drop and a boss guarantees at least a rare item.
- [ ] AC-35-22: Given the player opens the safe room, when comparing loot, then they can equip one melee weapon and two implants and see the stat or behaviour change.
- [ ] AC-35-23: Given items of different rarity, when compared, then higher rarity provides more or stronger modifiers.
- [ ] AC-35-24: Given the 20-perk pool, when leveling through a run, then all four perk categories can appear and owned perks are not offered again.
- [ ] AC-35-25: Given the player has unlocked content, when starting a run, then they can select a starting weapon and implants from the unlocked pool.

### 7.6 Meta and Persistence

- [ ] AC-35-26: Given a run ends, when rewards are calculated, then meta currency is granted from depth, kills, bosses and score.
- [ ] AC-35-27: Given the player is in the hub, when spending currency, then new weapons, implants, perk cards and small permanent boosts can be unlocked.
- [ ] AC-35-28: Given the player relaunches the game, when the hub loads, then currency, unlocks, permanent boosts and the local high score are restored from the single profile.
- [ ] AC-35-29: Given the player finishes a run, when the result is shown, then the score reflects depth, kills and style, and a new best score is saved.

### 7.7 Presentation and Quality

- [ ] AC-35-30: Given placeholder visuals, when characters block, dodge, are stunned, knocked down or defeated, then the state is readable from pose or animation alone.
- [ ] AC-35-31: Given the prototype is played, when hits, blocks, pickups and UI actions occur, then placeholder sound effects play and no music is required.
- [ ] AC-35-32: Given the cyberpunk setting, when zones and enemies are observed, then the world is conveyed through environment, props and factions without dialogue or cutscenes.
- [ ] AC-35-33: Given a multi-enemy fight at 1920x1080, when played on a typical mid-range Windows desktop, then the game holds a stable 60 FPS without perceptible input delay.
- [ ] AC-35-34: Given a 30-minute session with repeated runs, when played, then no crash, save corruption or blocking defect occurs.
- [ ] AC-35-35: Given keyboard/mouse or gamepad, when the player plays, then every gameplay action is performable with default bindings.
- [ ] AC-35-36: Given developer debug mode, when enabled, then seed entry, god mode, hitbox display and enemy spawn selection are available without affecting normal play.
- [ ] AC-35-37: Given the portable Windows build, when extracted on a clean machine, then it runs without installation and stores the single local profile correctly.
- [ ] AC-35-38: Given the finished prototype, when three playtesters each play, then each can complete a full run from title to death and restart.

## 8. Constraints

| ID | Constraint |
|---|---|
| C-35-01 | Engine is Godot 4.x with GDScript. |
| C-35-02 | Target platform is Windows desktop; keyboard/mouse and gamepad. The game is fully offline. |
| C-35-03 | Presentation is placeholder 2D pixel art with depth lanes; final art and audio belong to a later epic. |
| C-35-04 | One playable hero: a muscle man. No classes, firearms or multiple characters. |
| C-35-05 | The prototype is a lean proof set: 3 themes, 4 enemy roles, 2 base bosses, 6 weapons, 6 implants, 20 perks. |
| C-35-06 | Runs are endless with no victory state and no in-run save. |
| C-35-07 | One local profile and one difficulty. No online services, accounts or telemetry. |
| C-35-08 | Environmental storytelling only; no dialogue or cutscenes. |
| C-35-09 | Combat values, scaling curves and drop rates are provisional and tuned in the balancing child issue. |
| C-35-10 | Technical architecture is deliberately left to implementation child issues. |

## 9. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Endless scaling produces either trivial or impossible runs. | The core loop fails at its central promise. | Tune against the 3-to-5-zone target; keep all curves data-driven; validate in the balancing issue. |
| Per-run levels plus meta boosts make the player overpowered. | Runs stop ending; tension disappears. | Cap permanent boosts to small values; scale enemies from both level and depth; playtest. |
| Procedural arenas feel repetitive. | Replay motivation drops. | Use authored arena templates with varied composition and hazards; seed reproducibility for debugging. |
| Placeholder art cannot sell combat feel. | The prototype may read as technically correct but unfun. | Treat feel as the primary playtest signal; use pose readability and placeholder SFX; keep art replaceable. |
| Loot and perk pools create dominated choices. | Build decisions feel fake. | Keep the lean pool; validate that items and perks change behaviour; tune in the balancing issue. |
| Scope creep into final art, story or extra characters. | The prototype slips. | Out-of-scope list is binding; presentation moves to the later epic. |
| Meta progression undermines the restart loop. | Death feels pointless or too punishing. | Grant currency from depth, kills, bosses and score; expose clear unlocks; playtest restart motivation. |
| Save corruption across restarts. | Lost meta progress and trust. | Single versioned profile, validation on load and a clean reset path. |
| Debug tools leak into the player build. | Confusing or exploitable prototype. | Gate debug tooling behind developer mode; keep it out of normal UI. |
| Performance drops during multi-enemy fights. | Combat feel and readability suffer. | Set a 60 FPS target, test crowded arenas and bosses, keep placeholder asset budgets low. |

## 10. Child Issue Roadmap

GitHub will assign the next available numbers when these issues are created. The plan below assumes the nine in-scope children receive #36 to #44; the later presentation epic becomes #45. The existing combat requirements document for #36 is the detailed source for the first child.

### #36 - Core Beat 'em Up Combat Foundation

- **Goal:** Deliver the responsive movement and hand-to-hand combat foundation.
- **Scope:** Scrolling test street, lane movement, camera, facing, three-hit chain and finisher, heavy attack, block/guard break, dodge, grab/throw, hit reactions, health/defeat/restart, hit-stop and screen shake, one placeholder opponent, keyboard and gamepad.
- **Boundaries:** No enemy variety, bosses, progression, loot, generation, meta, UI shell or final presentation.
- **Depends on:** Nothing; this is the first child.
- **Acceptance summary:** A player can move, attack, block, dodge, grab, throw, take damage and restart on a test street, and combat feels immediate and readable with placeholders.
- **Detailed requirements:** `docs/issues/#36/requirements-36.md` (existing document).

### #37 - Enemy Roster and Behaviors

- **Goal:** Populate arenas with readable, role-driven opposition that tests the combat foundation.
- **Scope:** Brawler, ranged, heavy and agile roles; one elite variant per role with a modifier and improved loot; human gang and robot mixes; wave spawning of two to four; four-to-eight-enemy arenas; role-specific telegraphs and reactions.
- **Boundaries:** No bosses, scaling formulas, loot tables or procedural generation; those belong to #39, #40, #41 and #38.
- **Depends on:** #36.
- **Acceptance summary:** All four roles and their elites behave distinctly, remain readable, and can be defeated by the combat moveset.

### #38 - Procedural Zone Generation

- **Goal:** Generate seeded, branching zones from authored room templates.
- **Scope:** Three themes with palettes, props and one hazard each; three-to-five-arena zones; choose one of two routes; arena lock and safe-room flow; seeded reproducibility; debug seed entry.
- **Boundaries:** No enemy AI, boss design, loot balancing or meta rewards.
- **Depends on:** #36 and #37.
- **Acceptance summary:** A seed produces the same zone graph and arena composition; routes, hazards and safe rooms work end to end.

### #39 - Boss Encounters

- **Goal:** Add milestone boss fights that test the player's build and combat skill.
- **Scope:** A gang boss and a robot boss; telegraphed attacks and phases; a scaled variant with modifiers for the third theme; a boss every third zone with increasing tier; boss rewards hook.
- **Boundaries:** No new normal enemies beyond boss adds; no final art or music.
- **Depends on:** #36, #37 and #38.
- **Acceptance summary:** Bosses appear at the intended cadence, are readable and fair, scale into deeper tiers, and use theme hazards.

### #40 - Run Progression, Stats and Enemy Scaling

- **Goal:** Make in-run growth and enemy scaling create a 20-to-30-minute arc.
- **Scope:** XP from kills and clears; uncapped levels with diminishing returns; automatic core stats; three-perk offers with no duplicates and one reroll; queued level-ups; compact stat model; scaling from player level and zone depth.
- **Boundaries:** No loot generation, meta shop, boss design or UI shell.
- **Depends on:** #36, #37 and #38.
- **Acceptance summary:** A run produces meaningful levels and perk choices, and enemies scale to a fair death around zone 3 to 5.

### #41 - Loot, Weapons and Implants

- **Goal:** Add in-run build variety through equipment.
- **Scope:** Six melee weapons, six implants, two implant slots, four rarity tiers, one-to-three drops per arena, boss rare guarantee, modifier generation, safe-room comparison and equipping.
- **Boundaries:** No firearms, inventory grid, set bonuses or final item art.
- **Depends on:** #36, #37 and #40.
- **Acceptance summary:** Loot drops at the intended cadence, rarities differ meaningfully, and equipping changes stats or combat behaviour.

### #42 - Run Lifecycle, Meta Progression and Persistence

- **Goal:** Close the loop between death, persistent reward and the next run.
- **Scope:** Run start and end states; death and restart; meta currency from depth, kills, bosses and score; hub unlock shop; starting loadout; small permanent boosts; single local profile; save/load of meta and high score; score calculation.
- **Boundaries:** No run save, multiple profiles, online leaderboards or final UI polish.
- **Depends on:** #38, #39, #40 and #41.
- **Acceptance summary:** Death grants currency, the hub spends it, unlocks persist across launches, and a new run starts with the chosen loadout.

### #43 - UI, HUD, Menus and Run Summary

- **Goal:** Make the loop readable and operable.
- **Scope:** Title screen, hub shop UI, loadout screen, in-run HUD (health, level, XP, currency, score), safe-room screens for level-up and loot, route selection, pause, defeat screen, run summary and high-score display.
- **Boundaries:** No control remapping, settings suite, final art or localization.
- **Depends on:** #36 through #42.
- **Acceptance summary:** A player can navigate every loop state, understand their build and result, and restart without confusion using keyboard or gamepad.

### #44 - Balancing, Playtest and Prototype Acceptance

- **Goal:** Validate that the complete loop is fun, fair and stable.
- **Scope:** Tune combat, XP, perks, loot, scaling, economy and boss cadence; run structured playtests; verify all epic acceptance criteria; fix blocking defects; produce the portable Windows build.
- **Boundaries:** No new systems, content beyond the lean proof set, final art, music or story.
- **Depends on:** #36 through #43.
- **Acceptance summary:** All #35 acceptance criteria pass, three testers complete a full run, a 30-minute session is stable, and the portable build is ready.

### #45 - Presentation Epic (outside this epic)

- **Goal:** Replace placeholders with final pixel art, animation, sound effects and music.
- **Scope:** Final character and enemy animation, environment art, VFX, UI skinning, SFX and music.
- **Boundaries:** Not required for #35 acceptance. Tracked separately so the prototype epic can close on gameplay.
- **Depends on:** #35.

## 11. Traceability Matrix

| Decision / Source | Requirements | Acceptance Criteria | Child Issue |
|---|---|---|---|
| Complete run loop | FR-35-01, FR-35-02, FR-35-07 | AC-35-01, AC-35-02, AC-35-03 | #42, #43 |
| Run length and depth | FR-35-03, FR-35-32 | AC-35-04, AC-35-20 | #40, #44 |
| Seeded generation | FR-35-04, FR-35-05, NFR-35-08 | AC-35-06 | #38 |
| No run save | FR-35-06, C-35-06 | AC-35-03 | #42 |
| Zone and arena structure | FR-35-08 to FR-35-12 | AC-35-05, AC-35-07, AC-35-08 | #38 |
| Themes and hazards | FR-35-13, FR-35-14 | AC-35-10 | #38 |
| Boss cadence and variants | FR-35-15, FR-35-19 to FR-35-21 | AC-35-09, AC-35-13, AC-35-14 | #39 |
| Enemy roles and elites | FR-35-16 to FR-35-18 | AC-35-11, AC-35-12 | #37 |
| XP and leveling | FR-35-22 to FR-35-29 | AC-35-15 to AC-35-18 | #40 |
| Perk pool and offers | FR-35-25, FR-35-26, FR-35-30 | AC-35-16, AC-35-24 | #40 |
| Enemy scaling | FR-35-31, FR-35-32 | AC-35-19, AC-35-20 | #40, #44 |
| Loot and equipment | FR-35-33 to FR-35-39 | AC-35-21 to AC-35-23 | #41 |
| Starting loadout | FR-35-42 | AC-35-25 | #42, #43 |
| Meta currency and shop | FR-35-40, FR-35-41 | AC-35-26, AC-35-27 | #42 |
| Persistence | FR-35-43, FR-35-44, NFR-35-09 | AC-35-28 | #42 |
| Score and high score | FR-35-46, FR-35-47 | AC-35-29 | #42, #43 |
| Placeholder presentation | FR-35-48 to FR-35-51, NFR-35-07, NFR-35-11 | AC-35-30 to AC-35-32 | #36, #43, #45 |
| Performance | NFR-35-01, NFR-35-02 | AC-35-33, AC-35-34 | #44 |
| Controls | FR-35-56, NFR-35-05 | AC-35-35 | #36, #43 |
| Debug tools | FR-35-52, FR-35-53 | AC-35-36 | #38, #44 |
| Portable build | FR-35-54 | AC-35-37 | #44 |
| Playtest acceptance | Section 12 | AC-35-38 | #44 |
| Constraints | C-35-01 to C-35-10 | Verified by review | All |

## 12. Prototype Definition of Done

The epic is accepted when all of the following are true:

1. Every acceptance criterion in section 7 passes.
2. Three playtesters each complete a full run from title screen to death and restart.
3. A 30-minute session with repeated runs is stable at 1080p and 60 FPS on a typical mid-range Windows desktop.
4. The portable Windows build runs on a clean machine without installation.
5. The lean proof set is present: 3 themes, 4 enemy roles plus elites, 2 base bosses, 6 weapons, 6 implants and 20 perks.
6. All tuning values remain data-driven and adjustable for future balancing.
7. No out-of-scope system (final art, story, multiplayer, online, extra characters, run save) has been introduced.

## 13. Decision Log

| Decision | Choice |
|---|---|
| Interview output | Epic requirements plus child roadmap, then child issues after review. |
| Prototype goal | End-to-end playable run. |
| Presentation | 2D pixel art with beat 'em up depth lanes. |
| Zone structure | Branching arena rooms, 3 to 5 per zone, choose one of two. |
| Run shape | Endless escalating zones, no victory state. |
| Run length | 20 to 30 minutes; average depth 3 to 5 zones. |
| Leveling | Per-run, uncapped with diminishing returns; auto stats plus one of three perks. |
| Stat model | Compact: health, damage, attack speed, move speed, crit chance, armor. |
| Perk pool | 20 cards across offense, defense, utility and cyberware. |
| Loot | Six melee weapons, six implants, two implant slots, four rarities. |
| Enemy scaling | Player level plus zone depth. |
| Boss cadence | Every third zone; two base bosses with scaled variants. |
| Meta progression | Currency plus unlocks plus small permanent boosts. |
| Death | Restart the run; keep meta currency and high score; no in-run save. |
| Persistence | Single local profile. |
| Level-up handling | Queued and resolved in the safe room; random three, no duplicates, one free reroll. |
| XP sources | Kills plus arena, zone and boss clears. |
| Between-arena flow | Safe room with loot, level-ups and route choice. |
| Enemy roster | Brawler, ranged, heavy, agile; one elite variant per role; gangs and robots. |
| Arena scale | Four to eight enemies in waves of two to four. |
| Generation | Authored room templates assembled into a seeded procedural graph. |
| Seed use | Random per run; developer seed entry, no sharing UI. |
| Themes | Neon slum, industrial district, corporate tower; one hazard each. |
| Presentation scope | Placeholder art and SFX only; no music; final presentation in #45. |
| Narrative | Environmental storytelling only. |
| Difficulty | Single difficulty; developer debug tools. |
| Scoring | Depth, kills and style; local high score. |
| Tech baseline | Godot 4.x, Windows, 1080p, 60 FPS, keyboard/mouse and gamepad. |
| Build delivery | Portable Windows build. |
| Definition of done | All AC pass; three testers complete a run; 30-minute stability. |

## 14. Glossary

| Term | Meaning |
|---|---|
| Run | One attempt from loadout selection to player death. |
| Zone | A themed chapter containing three to five arenas and a route; bosses appear every third zone. |
| Arena | A locked combat encounter cleared by defeating all enemies. |
| Safe room | The post-arena space for loot, level-ups and route choice. |
| Elite | A tougher variant of a base enemy role with a modifier and better loot. |
| Meta currency | Persistent currency earned during runs and spent in the hub. |
| Lean proof set | The minimum content needed to validate the loop, defined in section 3 and constraint C-35-05. |
| Depth lane | The limited into/out-of-screen movement band used by classic beat 'em ups. |
