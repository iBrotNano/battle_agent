# 05 — Building blocks

## C4 level 2 — containers

```mermaid
flowchart LR
    P[Player] -->|Keyboard / gamepad| OS[Desktop OS and drivers]
    OS -->|Device input| GAME[Battle Agent game\nGodot 4 / GDScript\none local process]
    GAME -->|Visual feedback| P
```

There is one deployable application container. The engine is part of the application runtime, not a separately operated service. No persistent data store is required for this feature.

## C4 level 3 — conceptual components

```mermaid
flowchart LR
    OS[OS / Godot device facilities] --> DEVICE[Device input and connection boundary]
    CATALOG[Fixed binding catalog] --> DEVICE
    DEVICE --> INTENT[Input arbitration and intent]
    INTENT --> HERO[Hero gameplay / combat]
    DEVICE --> SESSION[Session and pause coordinator]
    SESSION --> HERO
    SESSION --> UI[Start, pause, recovery and overview presentation]
    CATALOG --> UI
    UI --> SESSION
    UI -->|Start or navigate| HERO
```

| Component                                        | Responsibility and dependencies                                                                                                                                                                                                                          |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Device input and connection boundary             | Interpret keyboard and supported pad controls using the binding catalog; expose device-specific changes and connection state. Depends on Godot/OS device facilities, not hero internals.                                                                 |
| Fixed binding catalog                            | Authoritative fixed control/action descriptions used by both input and the read-only overview. It is project-controlled, never player-configurable.                                                                                                      |
| Input arbitration and intent                     | Combine independent action signals across devices, maintain source-specific movement and resolve conflicting direction, preserve meaningful press/release semantics, and expose gameplay intents in the same frame. Does not enforce combat state rules. |
| Hero gameplay / combat                           | Consume movement and independent action intents, apply hero-specific effects and legitimate combat constraints, and own the live combat state. Other hero-control issues must define actual action outcomes.                                             |
| Session and pause coordinator                    | Own active session, gamepad assignment, independent pause reasons and recovery transitions. Prevent simulation progression during pause, preserve live gameplay state, and gate gameplay input appropriately.                                            |
| Start, pause, recovery and overview presentation | Provide optional overview and navigation, explain disconnection, offer keyboard continuation and show current pause. Reads catalog; cannot alter bindings.                                                                                               |

## Fixed binding contract

| Hero action                 | Keyboard               | Gamepad                                 |
| --------------------------- | ---------------------- | --------------------------------------- |
| Move left/right             | A/D; Left/Right arrows | Left stick horizontal; D-pad left/right |
| Move up/down on depth plane | W/S; Up/Down arrows    | Left stick vertical; D-pad up/down      |
| Jump                        | Space                  | South: A / Cross                        |
| Light attack                | J                      | West: X / Square                        |
| Heavy attack                | K                      | North: Y / Triangle                     |
| Dodge                       | Left Shift             | East: B / Circle                        |
| Grab/throw                  | E                      | Right shoulder                          |
| Special                     | Q                      | Left shoulder                           |

Face-button positions are authoritative; labels are Xbox-style / PlayStation-style. The same catalog must cover every row and both movement alternatives in the overview and input mapping, including labels. Exact physical-vs-logical keyboard key interpretation and layout coverage need platform playtest and approval. The special intent is generic; the hero owns its effect.
