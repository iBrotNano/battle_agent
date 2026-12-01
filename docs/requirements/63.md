# Requirements - Issue #63: Fixed keyboard and gamepad control mappings

| Field  | Value                                                                                                      |
| ------ | ---------------------------------------------------------------------------------------------------------- |
| Issue  | [https://github.com/iBrotNano/battle_agent/issues/63](https://github.com/iBrotNano/battle_agent/issues/63) |
| Status | Final                                                                                                      |
| Date   | 2026-12-01                                                                                                 |
| Owner  | Marcel Melzig (@iBrotNano)                                                                                 |

## 1. Business Goal

Players must be able to pick up either a keyboard or a standard modern gamepad and immediately perform every hero action using fixed defaults, with no setup, remapping, or control settings screen. This removes input friction from the core combat loop and establishes the control foundation all other hero-control issues build on.

The change succeeds when a player can reach every listed action on both devices, can freely combine devices and actions, and never loses progress because a controller disconnected. Technical implementation is deliberately left open.

## 2. Stakeholders

| Stakeholder                        | Interest                                                                                 |
| ---------------------------------- | ---------------------------------------------------------------------------------------- |
| Project owner (Marcel Melzig)      | Defines scope, accepts the prototype, decides whether production continues.              |
| Player / playtester                | Expects every hero action to work immediately on either device, without configuration.   |
| Game design and balancing          | Relies on consistent, fixed control triggers when tuning combat feel and hero abilities. |
| Child issue owners (hero controls) | Depend on this issue as the shared control foundation for movement and combat actions.   |
| Future presentation epic           | Replaces placeholder visuals and audio with final pixel art, animation and sound.        |

## 3. Scope / Out of Scope

### In Scope

- Fixed default keyboard bindings for every hero action.
- Fixed default gamepad bindings for every hero action on standard modern controllers.
- Every listed action reachable on both devices: move left/right, move up/down (depth), jump, light attack, heavy attack, dodge, grab/throw, special.
- Keyboard and gamepad both active and combinable at any time during play.
- Free directional analog movement.
- Gamepad disconnect handling that protects the player's progress, with automatic resume on reconnect.
- A read-only in-game controls overview showing both devices' defaults, reachable from the pause menu and the start screen.
- Immediate, no-perceptible-lag input response.

### Out of Scope

- Remapping, custom bindings, or multiple control presets.
- A control settings screen.
- Touch controls.
- Accessibility-specific control options.
- Local multiplayer, multiple simultaneous players, or multiple gamepads in active play.
- Legacy, generic, or non-standard controllers.
- Contextual on-screen button prompts during combat (the read-only overview is the agreed discovery mechanism).
- Menu-navigation bindings beyond what is needed to open the pause menu and controls overview.

## 4. Functional Requirements

### 4.1 Fixed Keyboard Defaults

| ID       | Requirement                                                                                                                          |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| FR-63-1  | The player can move the hero left and right using the **A** and **D** keys.                                                          |
| FR-63-2  | The player can move the hero up and down on the depth plane using the **W** and **S** keys. Depth movement is distinct from jumping. |
| FR-63-3  | The arrow keys mirror the same movement actions as WASD (left/right and depth).                                                      |
| FR-63-4  | The player can jump using the **Space** key.                                                                                         |
| FR-63-5  | The player can perform a light attack using the **J** key.                                                                           |
| FR-63-6  | The player can perform a heavy attack using the **K** key.                                                                           |
| FR-63-7  | The player can dodge using the **Left Shift** key.                                                                                   |
| FR-63-8  | The player can grab/throw using the **E** key.                                                                                       |
| FR-63-9  | The player can trigger their hero's special action using the **Q** key.                                                              |
| FR-63-10 | Every action above is reachable on the keyboard using only the fixed defaults, with no remapping.                                    |

### 4.2 Fixed Gamepad Defaults

| ID       | Requirement                                                                                                                           |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| FR-63-11 | The player can move the hero in any direction using the left analog stick, with free directional movement rather than 8-way snapping. |
| FR-63-12 | The D-pad mirrors movement as an alternative to the left analog stick.                                                                |
| FR-63-13 | The player can jump using the south face button (A on Xbox-style, Cross on PlayStation-style controllers).                            |
| FR-63-14 | The player can perform a light attack using the west face button (X on Xbox-style, Square on PlayStation-style controllers).          |
| FR-63-15 | The player can perform a heavy attack using the north face button (Y on Xbox-style, Triangle on PlayStation-style controllers).       |
| FR-63-16 | The player can dodge using the east face button (B on Xbox-style, Circle on PlayStation-style controllers).                           |
| FR-63-17 | The player can grab/throw using the right shoulder button.                                                                            |
| FR-63-18 | The player can trigger their hero's special action using the left shoulder button.                                                    |
| FR-63-19 | Every action above is reachable on a standard modern gamepad using only the fixed defaults, with no remapping.                        |

### 4.3 Both Devices Live and Combinable

| ID       | Requirement                                                                                                                                            |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| FR-63-20 | Keyboard and gamepad are both active whenever connected; the player can switch between them at any moment during play without setup, menu, or restart. |
| FR-63-21 | Inputs from both devices can be combined in the same moment, for example moving with the analog stick while attacking on the keyboard.                 |
| FR-63-22 | The player can combine actions freely — moving while attacking, jumping while moving, and similar overlaps — as allowed by the combat design.          |

### 4.4 Disconnect and Reconnect

| ID       | Requirement                                                                                                              |
| -------- | ------------------------------------------------------------------------------------------------------------------------ |
| FR-63-23 | If the gamepad disconnects during play, play pauses and the player is clearly informed.                                  |
| FR-63-24 | While paused after a disconnect, the player is offered the option to continue with the keyboard so progress is not lost. |
| FR-63-25 | When the gamepad reconnects, play resumes automatically and both devices are live again.                                 |
| FR-63-26 | No combat progress or player state is lost because of a gamepad disconnect.                                              |

### 4.5 Controls Overview

| ID       | Requirement                                                                             |
| -------- | --------------------------------------------------------------------------------------- |
| FR-63-27 | A read-only controls overview lists all default bindings for both keyboard and gamepad. |
| FR-63-28 | The overview is reachable from the pause menu and from the start screen.                |
| FR-63-29 | The overview never allows editing; it displays fixed defaults only.                     |
| FR-63-30 | The overview is optional and never forced; a player who skips it can still play.        |

### 4.6 Fixed Controls

| ID       | Requirement                                                                                                                                                             |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-63-31 | In the prototype, controls are fixed and cannot be remapped by the player.                                                                                              |
| FR-63-32 | Every listed hero action has a documented default trigger per device; movement additionally supports a mirrored alternative (arrow keys on keyboard, D-pad on gamepad). |
| FR-63-33 | "Special" is a single trigger per hero; its effect may differ by hero but the trigger stays the same.                                                                   |

## 5. Non Functional Requirements

| ID       | Requirement                                                                                                                        |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| NFR-63-1 | Player input registers within the same frame; players must not perceive lag, dropped inputs, or stuck actions.                     |
| NFR-63-2 | Every action triggers consistently and reliably for the full duration of a play session.                                           |
| NFR-63-3 | The controls overview is readable and shows every action with its keyboard and gamepad trigger.                                    |
| NFR-63-4 | Standard modern gamepads (Xbox-style and PlayStation-style) are supported with the positional face-button mapping described above. |
| NFR-63-5 | Gamepads can be connected or disconnected during an active session without restarting the game.                                    |
| NFR-63-6 | The change is single-player; no simultaneous multi-player input requirement applies.                                               |
| NFR-63-7 | No new security, privacy, or regulatory obligations are introduced by this change.                                                 |
| NFR-63-8 | Technical implementation is deliberately left open.                                                                                |

## 6. User Stories

### US-63-1 - Play with a keyboard

As a player using a keyboard, I want every hero action bound to a fixed default key, so that I can fight without configuring anything.

### US-63-2 - Play with a gamepad

As a player using a standard modern gamepad, I want every hero action bound to a fixed default button, so that I can fight without configuring anything.

### US-63-3 - Switch devices mid-play

As a player with both a keyboard and a gamepad connected, I want both to stay live and combinable, so that I can switch or mix devices at any moment without interrupting play.

### US-63-4 - Recover from a disconnect

As a player whose gamepad disconnects mid-fight, I want play to pause and offer the keyboard, then resume automatically when the gamepad returns, so that I never lose progress.

### US-63-5 - Learn the controls

As a new player, I want a read-only overview of the default controls on the start screen and in the pause menu, so that I can learn the bindings without a settings screen.

## 7. Acceptance Criteria

### 7.1 Fixed Keyboard Defaults

- [ ] AC-63-1: Given a keyboard, when the player uses the fixed defaults, then move left/right, move up/down (depth), jump, light attack, heavy attack, dodge, grab/throw, and special are all reachable.
- [ ] AC-63-2: Given a keyboard, when the player presses W/S, then the hero moves on the depth plane and does not jump.
- [ ] AC-63-3: Given a keyboard, when the player uses the arrow keys, then the same movement actions as WASD occur.

### 7.2 Fixed Gamepad Defaults

- [ ] AC-63-4: Given a standard modern gamepad, when the player uses the fixed defaults, then move, jump, light attack, heavy attack, dodge, grab/throw, and special are all reachable.
- [ ] AC-63-5: Given a gamepad, when the player moves the left stick, then the hero moves freely in the pointed direction, including diagonals.
- [ ] AC-63-6: Given a gamepad, when the player uses the D-pad, then the same movement actions occur.

### 7.3 Both Devices Live and Combinable

- [ ] AC-63-7: Given both devices are connected, when the player switches from one to the other mid-fight, then play continues without setup, menu, or restart.
- [ ] AC-63-8: Given both devices are connected, when the player moves on the gamepad and attacks on the keyboard in the same moment, then both inputs register.
- [ ] AC-63-9: Given the player is moving, when they attack, jump, dodge, grab, or use special as combat design allows, then the actions combine without blocking movement.

### 7.4 Disconnect and Reconnect

- [ ] AC-63-10: Given the player is in combat on a gamepad, when the gamepad disconnects, then play pauses and the player is clearly informed.
- [ ] AC-63-11: Given play is paused after a gamepad disconnect, when the player chooses to continue with the keyboard, then play resumes on the keyboard without losing progress.
- [ ] AC-63-12: Given play is paused after a gamepad disconnect, when the gamepad reconnects, then play resumes automatically and both devices are live again.

### 7.5 Controls Overview

- [ ] AC-63-13: Given the start screen, when the player opens the controls overview, then all keyboard and gamepad defaults are shown read-only.
- [ ] AC-63-14: Given the pause menu, when the player opens the controls overview, then all keyboard and gamepad defaults are shown read-only.
- [ ] AC-63-15: Given the controls overview is open, when the player attempts to change a binding, then no change is possible.
- [ ] AC-63-16: Given the player skips the controls overview, when they start play, then they can still perform every action.

### 7.6 Fixed Controls

- [ ] AC-63-17: Given the prototype, when the player looks for remapping, then controls are fixed and cannot be remapped.
- [ ] AC-63-18: Given automated reachability checks, when run against both devices, then every listed action is triggered successfully from the fixed defaults.

## 8. Constraints

| ID     | Constraint                                                                                                                               |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| C-63-1 | Controls are fixed in the prototype; no remapping, presets, or settings screen.                                                          |
| C-63-2 | Single player only; no local multiplayer or multiple simultaneous gamepads.                                                              |
| C-63-3 | Support is limited to standard modern gamepads with positional face buttons (Xbox-style and PlayStation-style).                          |
| C-63-4 | The exact key and button choices are tunable defaults, but the complete documented set must remain reachable and fixed in the prototype. |
| C-63-5 | The work is tied to the prototype milestone; no separate fixed business deadline.                                                        |
| C-63-6 | Touch controls and accessibility-specific control options are excluded.                                                                  |
| C-63-7 | Technical implementation deliberately left open.                                                                                         |

## 9. Risks

| Risk                                                                        | Impact                                                     | Mitigation                                                                                            |
| --------------------------------------------------------------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Default bindings conflict on some keyboard layouts or are awkward to reach. | Players cannot perform all actions comfortably.            | Validate all default bindings during playtest; keep choices tunable before prototype freeze.          |
| Combining both live devices causes conflicting or stuck inputs.             | Combat feels broken or player loses control.               | Explicitly test simultaneous mixed-device input, including pressed-then-released combinations.        |
| Standard gamepads report face buttons differently across families.          | Actions map to the wrong buttons on one controller family. | Use positional face-button semantics and verify on both Xbox-style and PlayStation-style controllers. |
| A disconnect pause interrupts combat flow.                                  | Player frustration even though progress is protected.      | Show a clear message, offer keyboard immediately, and resume automatically on reconnect.              |
| The controls overview expands beyond a read-only list.                      | Scope creep toward a settings screen.                      | Keep the overview strictly read-only and non-editable.                                                |
| Diagonal or free analog movement feels imprecise.                           | Players miss intended directions in combat.                | Playtest free directional movement and adjust the movement interpretation within the fixed binding.   |

## 10. Traceability Matrix

| Decision / Source                                                      | Requirements         | Acceptance Criteria            |
| ---------------------------------------------------------------------- | -------------------- | ------------------------------ |
| Issue #63 scope: fixed keyboard defaults                               | FR-63-1 to FR-63-10  | AC-63-1 to AC-63-3             |
| Issue #63 scope: fixed gamepad defaults                                | FR-63-11 to FR-63-19 | AC-63-4 to AC-63-6             |
| Interview: both devices live and freely combinable                     | FR-63-20 to FR-63-22 | AC-63-7 to AC-63-9             |
| Interview: disconnect pauses, keyboard offered, reconnect resumes      | FR-63-23 to FR-63-26 | AC-63-10 to AC-63-12           |
| Interview: read-only overview in pause menu and start screen, optional | FR-63-27 to FR-63-30 | AC-63-13 to AC-63-16           |
| Issue #63 acceptance: fixed, cannot be remapped                        | FR-63-31 to FR-63-33 | AC-63-17 to AC-63-18           |
| Interview: immediate responsiveness, modern gamepads, hot-plug         | NFR-63-1 to NFR-63-5 | AC-63-10 to AC-63-12, AC-63-18 |
| Interview: success judged by automated reachability checks             | FR-63-10, FR-63-19   | AC-63-18                       |
| Interview: special is one hero-specific trigger                        | FR-63-33             | AC-63-1, AC-63-4               |
| Interview: free directional analog movement                            | FR-63-11             | AC-63-5                        |

## 11. Prototype Definition of Done

- All fixed keyboard and gamepad defaults are documented and implemented.
- Every listed hero action is reachable on both devices using only the defaults.
- Both devices work live and can be combined in the same moment.
- Gamepad disconnect pauses play, offers the keyboard, and reconnect resumes automatically without progress loss.
- A read-only controls overview is available from the start screen and pause menu and cannot be edited.
- Analog movement is free directional.
- Automated reachability checks pass for every action on both devices.
- No remapping, presets, touch controls, or local multiplayer are present.

## 12. Decision Log

| Decision            | Choice                                                                                                                           |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Player count        | Single player only.                                                                                                              |
| Device switching    | Keyboard and gamepad both live; switch at any time, including mid-fight.                                                         |
| Mixed-device input  | Inputs from both devices combine in the same moment.                                                                             |
| Gamepad support     | Standard modern gamepads only (Xbox-style and PlayStation-style, positional face buttons).                                       |
| Depth movement      | Separate depth plane from jump; W/S and left-stick up/down move on the depth plane.                                              |
| Action combinations | Free combination as allowed by combat design; no one-action-at-a-time restriction.                                               |
| Keyboard defaults   | A/D left-right, W/S depth, Space jump, J light, K heavy, Left Shift dodge, E grab/throw, Q special; arrow keys mirror movement.  |
| Gamepad defaults    | Left stick/D-pad move, south button jump, west light, north heavy, east dodge, right shoulder grab/throw, left shoulder special. |
| Analog movement     | Free directional, including diagonals.                                                                                           |
| Disconnect behavior | Pause, inform the player, offer keyboard; reconnect resumes automatically.                                                       |
| Controls overview   | Read-only; reachable from start screen and pause menu; optional, never forced.                                                   |
| Special action      | One trigger per hero; effect may vary by hero.                                                                                   |
| Responsiveness      | Immediate, no perceptible lag, no dropped inputs or stuck actions.                                                               |
| Success measure     | Automated reachability checks for every action on both devices.                                                                  |
| Timeline            | Tied to the prototype milestone.                                                                                                 |
| Remapping           | Not available in the prototype.                                                                                                  |

## 13. Glossary

Project-wide terms are defined in [docs/glossary.md](../../glossary.md).
