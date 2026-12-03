## Problem Statement

Players currently lack a documented, dependable control foundation for the prototype. Without fixed defaults that work immediately on keyboard and standard gamepads, players cannot reliably reach every hero action, combine movement and combat inputs, or recover from a controller disconnect without risking the running session. Discovering the bindings should not require a configuration flow, and input mappings must not diverge between gameplay and any control information shown to players.

## Solution

Provide fixed, documented keyboard and standard modern gamepad bindings for all defined hero actions. Keep keyboard and one assigned gamepad eligible concurrently, expose independent movement sources and action intents to hero gameplay, and let combat—not a global input lock—decide which action combinations take effect. Analog movement remains continuous, including diagonals.

Provide a read-only controls overview from the start screen and pause menu, sourced from the same authoritative fixed binding catalog used to interpret input. Protect a running session when its assigned gamepad disconnects: pause simulation, explain the interruption, offer keyboard continuation, and clear the disconnect pause automatically when a supported gamepad becomes available. Preserve independent pause reasons and the live in-memory session state.

## User Stories

1. As a keyboard player, I want to move horizontally with A and D, so that I can control the hero without configuring anything.
2. As a keyboard player, I want to move up and down the depth plane with W and S, so that depth movement is distinct from jumping.
3. As a keyboard player, I want the arrow keys to mirror WASD movement, so that I have an alternative fixed movement layout.
4. As a keyboard player, I want to jump with Space, so that the jump action is immediately available.
5. As a keyboard player, I want to use J for light attack and K for heavy attack, so that both attack intents have stable defaults.
6. As a keyboard player, I want to dodge with Left Shift, so that dodge is available without a settings screen.
7. As a keyboard player, I want to use E for grab/throw, so that the grab/throw action is immediately reachable.
8. As a keyboard player, I want to use Q for my hero's special action, so that the trigger remains consistent even when the special effect differs by hero.
9. As a keyboard-only player, I want every listed hero action to work using only the fixed defaults, so that I can start playing without a gamepad or remapping.
10. As a gamepad player, I want the left stick to move in any direction continuously, including diagonals, so that movement follows the direction and magnitude I choose rather than snapping to eight directions.
11. As a gamepad player, I want the D-pad to mirror movement, so that I can use digital movement as an alternative to the left stick.
12. As a gamepad player, I want jump on the south face-button position (A on Xbox-style and Cross on PlayStation-style pads), so that the same positional mapping works across supported controller families.
13. As a gamepad player, I want light attack on the west face-button position (X / Square), so that the attack has a consistent positional default.
14. As a gamepad player, I want heavy attack on the north face-button position (Y / Triangle), so that the attack has a consistent positional default.
15. As a gamepad player, I want dodge on the east face-button position (B / Circle), so that dodge has a consistent positional default.
16. As a gamepad player, I want grab/throw on the right shoulder button, so that the action is immediately reachable.
17. As a gamepad player, I want my hero's special action on the left shoulder button, so that every hero uses one fixed special trigger per device.
18. As a standard modern gamepad player, I want every listed hero action reachable from the fixed defaults, so that I can play without a setup step.
19. As a player with both a keyboard and gamepad connected, I want both devices to remain live, so that I can change devices at any point in play without opening a menu or restarting.
20. As a player, I want to move on one device while acting on the other, so that mixed-device inputs register together rather than one device suppressing the other.
21. As a player, I want movement and independent action inputs to overlap when combat permits, so that there is no input-wide one-action-at-a-time restriction.
22. As a player, I want a released input from one source not to cancel the same action still held by another source, so that combined input has reliable press and release behavior.
23. As a player, I want short taps and sustained inputs to register without perceptible delay, dropped edges, or stuck actions, so that controls remain responsive and dependable throughout a session.
24. As a player whose assigned gamepad disconnects during play, I want gameplay to pause before stale gamepad input can advance combat, so that my live session is protected.
25. As a player whose gamepad disconnects, I want a clear notice and an immediate option to continue using the keyboard, so that I can choose to keep playing without losing progress.
26. As a player who continues with the keyboard, I want the current hero and combat state retained in memory, so that continuation does not reset or reload the session.
27. As a player whose supported gamepad reconnects, I want the disconnect pause to clear automatically and the gamepad to become live again, so that I can return to it without restarting.
28. As a player who reconnects while manually paused, I want the manual pause to remain in effect, so that reconnection does not cancel an unrelated pause.
29. As a keyboard-only player, I want the game to start and continue normally when no gamepad is connected, so that gamepad availability is not a prerequisite for play.
30. As a player, I want a newly connected supported gamepad adopted when no pad is assigned, so that hot-plug works during the session.
31. As a new player, I want a readable, optional overview of every keyboard and gamepad binding from the start screen, so that I can learn the controls before play.
32. As a player, I want to open the same overview from the pause menu and return to the screen I came from, so that I can check controls without losing my place.
33. As a player, I want the overview to be read-only and reflect fixed defaults, so that it cannot become a remapping or settings flow.
34. As a player who skips the overview, I want to start play and use all actions normally, so that learning the controls is never a mandatory gate.
35. As a game designer or owner, I want gameplay interpretation and the overview to share one project-maintained binding catalog, so that displayed triggers and actual behavior stay consistent.
36. As a future hero-control implementer, I want generic movement and action intents separated from physical device details, so that hero-specific effects can consume them without duplicating input mappings.

## Implementation Decisions

- **System shape:** Keep the feature within one local, single-process Godot 4/GDScript application. Use conceptual module boundaries rather than introducing services, network dependencies, persistence, or a prescribed scene/script layout.
- **Device input boundary:** Interpret keyboard and supported gamepad inputs, report device connection changes, and keep physical/device-specific details out of hero gameplay and presentation.
- **Fixed binding catalog:** Maintain one authoritative, project-controlled catalog for input interpretation and the controls overview. It is fixed and non-editable for players, though project defaults may be revised before prototype freeze. It includes all of the following:

  | Hero action | Keyboard | Gamepad |
  | --- | --- | --- |
  | Move left/right | A/D; Left/Right arrows | Left stick horizontal; D-pad left/right |
  | Move up/down on depth plane | W/S; Up/Down arrows | Left stick vertical; D-pad up/down |
  | Jump | Space | South: A / Cross |
  | Light attack | J | West: X / Square |
  | Heavy attack | K | North: Y / Triangle |
  | Dodge | Left Shift | East: B / Circle |
  | Grab/throw | E | Right shoulder |
  | Special | Q | Left shoulder |

- **Positional gamepad mapping:** Face-button position is authoritative; the catalog and overview show Xbox-style and PlayStation-style labels. Support is limited to standard modern Xbox-style and PlayStation-style controllers. Validate actual reporting on approved OS/controller combinations rather than assuming it.
- **Movement sources and arbitration:** Treat keyboard, gamepad D-pad, and gamepad left stick as independent movement sources. The most recently meaningfully activated or changed active source wins; when it releases, fall back to the most recently active remaining source. Ignore stick drift inside a tunable dead zone. When same-frame ordering is indeterminate, use deterministic priority: stick, then D-pad, then keyboard. Preserve selected stick direction and magnitude without eight-way snapping. For simultaneous opposite directions within keyboard or D-pad, cancel opposing components; bound digital diagonals so they do not add speed.
- **Action contribution aggregation:** Track held contributions independently by device/control. A logical action press occurs when its aggregate changes from not-held to held, and its release occurs only after the last contribution ends. Short press/release edges must not disappear between samples. Actions remain independent from movement and each other; combat owns any legitimate restriction on their effects.
- **Gameplay seam:** Expose movement and generic hero-action intents to hero gameplay in the same frame the input is received, without making hero gameplay depend on physical device mappings. “Special” is a single fixed trigger per device; the hero owns its effect. This work establishes intent reachability and does not specify every action's combat outcome.
- **Pause and session ownership:** A session/pause coordinator owns the live session, one assigned gamepad, and independent pause reasons. The disconnect pause is separate from manual pause. Simulation is stopped whenever any pause reason remains; recovery and menu UI remain usable. Disconnect retains the active in-memory session, not a save/load or crash-recovery guarantee.
- **Gamepad assignment and recovery:** With no assigned pad, adopt the first available supported pad. Losing the assigned pad during active play adds a disconnect pause regardless of which device was last used; loss of an unassigned pad is ignored. A supported replacement can satisfy reconnection; physical identity is not guaranteed. Keyboard continuation clears only the disconnect pause. Reconnection clears only the disconnect pause and restores both device paths; neither recovery path clears manual pause.
- **Input state at pause/recovery boundaries:** On device loss remove that device's contributions. While paused, do not apply or queue gameplay intents; require fresh discrete presses after pause/recovery so a menu/recovery input cannot trigger combat on resume. Reconcile held state on pause, resume, device loss, and focus changes. On resume, movement may reflect currently held valid direction. If connection loss coincides with gameplay input, process loss before stale pad input can advance combat.
- **Presentation and menu access:** Provide an optional read-only overview from both the start screen and pause menu. Preserve the origin when entering the overview; returning from it does not resume a manually paused game. A gamepad disconnect notice offers keyboard continuation. Use Esc and gamepad Start/Menu as the minimal pause/menu entry defaults. Exact menu navigation and confirmation bindings remain a design gate; define only what is needed to open and operate the required pause, recovery, and overview flows, without adding a control settings screen.
- **Performance and platform gates:** Register received inputs within the same frame and add no intentional input-path latency. Measure visible end-to-end response with the selected Godot release and target hardware. Godot patch version, supported desktop OS/controller matrix, physical-versus-logical keyboard key interpretation, dead-zone/meaningful-change thresholds, quantitative latency target, and precise menu navigation are not validated decisions and must not be presented as such.
- **Scope boundary:** Single player and at most one assigned active gamepad. There is no remapping, custom preset, touch input, accessibility-specific control option, local multiplayer, multiple active gamepads, contextual combat prompts, or new persistent/networked service.

## Testing Decisions

- **Test external behavior:** Assert that physical/default triggers produce the documented hero-action or movement intent, that devices and actions combine as specified, and that session/UI behavior preserves progress. Avoid tests coupled to internal node names, scene layout, class structure, or implementation algorithms.
- **Device-to-intent reachability:** Exercise every keyboard and gamepad mapping, including both movement alternatives and special. Verify W/S and stick vertical produce depth movement rather than jump; check arrow keys and D-pad mirror their respective primary movement controls. Compare all displayed rows to the same catalog used by input.
- **Movement semantics:** Automate stick directions at multiple non-cardinal angles and magnitudes to prove continuous direction, including diagonals. Cover dead-zone filtering, source activation/change, source release fallback, same-frame tie priority, opposing digital input cancellation, and bounded digital diagonal movement.
- **Action edges and combinations:** Test same-frame receipt-to-intent registration, rapid taps, sustained input, releases, overlapping sources for one action, releasing one contributor while another remains held, simultaneous gamepad movement with keyboard attack, and movement overlapped with each action. Include pressed-then-released mixed-device scenarios to detect dropped or stuck states. Keep action registration assertions separate from combat-specific effect restrictions.
- **Session and recovery integration:** Verify disconnect pause is applied before further combat progress, the notice and keyboard option remain available, and state is unchanged across continuation. Cover reconnect auto-clearing the disconnect reason, keyboard continuation before a later reconnect, reconnect while manual pause remains active, no-pad startup, hot-plug adoption, unassigned-pad loss, removal of stale device contributions, and no queued/replayed gameplay action on resume.
- **Overview/UI integration:** From both start and pause, verify discoverability, complete readable keyboard/gamepad rows, read-only behavior, back-navigation to the origin, no unintended resume, and that skipping the overview does not block play.
- **Hardware/platform validation:** Automated simulated events cannot prove platform-specific controller reporting. Perform manual smoke tests using Xbox-style and PlayStation-style controllers on each approved desktop OS, verifying positional face-button labels, stick, D-pad, connect/disconnect and reconnect. Validate representative keyboard layouts/rollover and the actual Godot input/simulation timing on the selected release.
- **Reliability/performance:** Exercise repeated input, release, pause/resume, focus-change and hot-plug cycles over a sustained session. Instrument device receipt and intent-registration frame to establish same-frame registration; measure end-to-end response on the selected release/hardware. Do not claim a numerical latency threshold, OS coverage, or session-duration guarantee until owner-approved values and matrices exist.
- **Prior art:** No implementation or test suite exists in the repository at spec creation. The architecture's quality scenarios are the verification baseline: the device-to-intent boundary for mappings/arbitration, session/UI integration for disconnect and overview behavior, and manual OS/controller-family smoke tests for hardware compatibility. Establish corresponding automated tests when the conceptual components exist.

## Out of Scope

- Player-editable bindings, remapping, presets, or a control settings screen.
- Touch controls or accessibility-specific control options.
- Local multiplayer, multiple simultaneous players, or multiple active gamepads.
- Legacy, generic, or non-standard controllers.
- Contextual on-screen button prompts during combat.
- Menu navigation beyond the minimal inputs necessary for the pause menu, recovery choice, and controls overview.
- Defining the combat outcome or hero-specific implementation of each action; combat design and hero-control work own those semantics.
- Persistent saves, cross-device continuity, crash/process-exit recovery, cloud synchronization, network services, telemetry, or new personal-data handling.
- Guaranteed physical controller identity after disconnect; an available supported controller may satisfy reconnection.

## Further Notes

- Source material: finalized issue requirements in `docs/requirements/63.md`, especially FR-63-1–33, NFR-63-1–8, AC-63-1–18, and the prototype definition of done; architecture documentation in `docs/architecture/01-introduction.md` through `12-glossary.md`, and ADR 0001.
- The architecture is a proposal for a repository that contains requirements and architecture documentation but no executable game implementation. Its module boundaries are conceptual, and implementation must preserve the contracts rather than infer an existing code structure.
- Requirements establish “same frame” registration and no perceptible lag, but do not define a numerical latency budget, frame rate, hardware baseline, approved OS list, or session duration. These require validation/owner approval before quantitative claims.
- Keyboard physical-versus-logical key behavior and layout coverage remain open. The key names in the catalog are fixed defaults, not a claim that every international layout presents identical physical placement.
- Exact menu navigation/confirmation controls remain an architecture design gate; only Esc and gamepad Start/Menu are established as minimal pause/menu entry defaults.
- Disconnect recovery protects only the current running session. It does not add persistence guarantees beyond retaining the in-memory hero and combat state.
- Project defaults may be tuned before prototype freeze, but players cannot alter them. Any later remapping, multiplayer, or broader controller-support requirement needs a separate scope and architecture decision.
