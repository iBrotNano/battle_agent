# 07 — Deployment view

```mermaid
flowchart TB
    subgraph Desktop[Player desktop — approved OS TBD]
        subgraph Process[One local game process]
            Engine[Godot 4 runtime]
            Game[Game content and GDScript logic]
            Engine --- Game
        end
        Drivers[OS device drivers] --> Engine
        Display[Display] <-->|Visual output| Engine
    end
    Keyboard[Keyboard] --> Drivers
    Pad[One standard Xbox-style or PlayStation-style gamepad] --> Drivers
```

The prototype is packaged and distributed as a desktop Godot application using the project's eventual release process. The exact OS versions, engine patch, build tooling, distribution channel and supported controller/driver matrix remain unconfirmed; they must be fixed before release. No network service, remote deployment, telemetry pipeline or data migration is introduced.

Operational readiness means a reproducible engine/tool version, local automated checks, a manual hardware smoke test for each approved OS/controller family including hot-plug, and a rollback to the prior application build if a release regresses. Availability is local process and device availability, not a service uptime guarantee. Disconnect recovery preserves only the current running session. Logging, if added by the wider project, must not require collection of player input or personal data for this feature.
