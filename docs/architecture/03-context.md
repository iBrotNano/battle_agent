# 03 — System context

The system is a local game. The player supplies physical input through the desktop OS and observes the game and control information through the display. The operating system and engine mediate devices; there is no server or account dependency in this scope.

```mermaid
flowchart LR
    P[Player] -->|Keyboard and standard gamepad| OS[Desktop OS and device drivers]
    OS -->|Input and connection changes| G[Battle Agent prototype local game]
    G -->|Gameplay, pause and controls overview| P
```

| Boundary                  | Contract                                                                                                                                                                         |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Player ↔ game             | Fixed actions, optional overview and clear disconnect recovery; no input configuration.                                                                                          |
| Desktop OS/drivers ↔ game | Device events and controller identity/positional mapping as provided by Godot on the supported desktop platform. Validate hot-plug and both controller families per approved OS. |
| Game ↔ external services  | None required by this change.                                                                                                                                                    |

The supported OS matrix and the exact device/driver combinations are release decisions, not established repository facts.
