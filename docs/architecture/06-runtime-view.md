# 06 — Runtime view

## Frame input and independent actions

```mermaid
sequenceDiagram
    actor Player
    participant OS as OS / Godot
    participant Input as Input boundary & arbitration
    participant Hero as Hero gameplay
    Player->>OS: Stick direction and keyboard attack
    OS->>Input: Device changes in frame
    Input->>Input: Resolve direction retain action edges
    Input->>Hero: Movement and attack intents in same frame
    Hero->>Hero: Apply permitted combat behavior
```

Input processing must not insert an intentional frame of latency. A press and release between samples must not disappear; releases must not leave an action stuck. Track contributions separately so releasing one device or an alternate key does not release an action still held by another. Movement sources remain separate for arbitration; opposite directions within the digital keyboard or D-pad cancel, and diagonal digital direction is bounded to avoid extra speed. For action edges, a logical press is produced when the aggregate transitions from not held to held and a release when the last contribution ends; separate actions remain independent. Combat may impose its own rules. Validate Godot's event and simulation timing on the selected release: same-frame registration is required, while visible simulation/update timing must be measured and approved rather than assumed.

## Disconnect and recovery

```mermaid
sequenceDiagram
    participant Device as Device boundary
    participant Session as Session / pause coordinator
    participant UI as Recovery presentation
    participant Hero as Live gameplay
    Device->>Session: Assigned gamepad disconnected
    Session->>Hero: Suspend simulation without reset
    Session->>UI: Show disconnect and keyboard option
    alt Player chooses keyboard
        UI->>Session: Continue with keyboard
        Session->>Session: Clear disconnect pause only
    else Supported gamepad becomes available
        Device->>Session: Adopt available pad
        Session->>Session: Clear disconnect pause only
    end
    Session->>Hero: Resume only if no pause reasons remain
```

- A device loss removes only that device's contributions, preventing stale direction and stuck buttons; keyboard input remains available. The paused session retains hero, combat, and progress state without restarting the scene or loading a save.
- The disconnect notice and keyboard option remain usable while gameplay is paused. Reconnection automatically clears the disconnect reason and restores both device paths, without dismissing an independently opened manual pause or its overview. If keyboard continuation occurred first, a later connection simply makes the pad live; it must not alter another pause.
- Initial absence of a gamepad does not pause a keyboard-only session. A pad connected during play is adopted automatically when no pad is assigned. Only loss of the assigned pad during play creates the disconnect reason; ignore unassigned-device loss. Multiple active pads are out of scope.
- While paused, menu/recovery input remains usable and gameplay intents are not applied or replayed as queued attacks on resume. Reconcile held states on pause, resume, device loss and focus changes; require fresh discrete presses after a pause so recovery/menu input cannot inadvertently trigger combat. Resumed movement reflects currently held valid directional input. Handle focus loss without inventing a new persistence guarantee.

## Overview and pause activity

```mermaid
flowchart TD
    Start[Start screen] -->|Optional| Overview[Read-only controls overview]
    Overview -->|Back| Origin[Return to originating screen]
    Start -->|Start play| Play[Active gameplay]
    Play -->|Esc / Start-Menu| Pause[Manual pause menu]
    Pause -->|Controls| Overview
    Pause -->|Resume| Play
    Play -->|Assigned pad disconnects| Recovery[Disconnect pause and notice]
    Recovery -->|Keyboard continue or supported pad available| Check{Other pause reason?}
    Check -->|No| Play
    Check -->|Yes| Pause
```

The overview preserves its origin and offers a way back; opening it from the pause menu does not resume the game. A disconnect occurring while an active session is manually paused adds a disconnect reason and informs the player; a reconnect clears only that reason. The diagram abstracts simultaneous pause reasons rather than implying manual pause is discarded.

## Event flow

```mermaid
flowchart LR
    Change[Physical control change] --> Decode[Device-specific interpretation]
    Decode --> State[Source contribution state]
    State --> Resolve[Movement arbitration / action transitions]
    Resolve --> Gate{Session permits gameplay?}
    Gate -->|Yes| Intents[Hero intents]
    Gate -->|No| Discard[No queued gameplay action]
    Connection[Connection change] --> Pause[Assignment and pause reasons]
    Pause --> Gate
    Pause --> Notice[Recovery presentation]
```

This is an in-process conceptual event flow, not an event-sourcing or durable messaging design. If connection and gameplay changes coincide, connection loss must be recognized before gameplay can advance on stale pad input.
