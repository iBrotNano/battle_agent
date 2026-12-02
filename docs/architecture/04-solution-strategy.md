# 04 — Solution strategy

Use a **modular monolith**: a single locally deployed Godot 4/GDScript game. Separate device interpretation, fixed control definitions, gameplay intent, session/pause coordination and presentation behind clear contracts. All are in-process; no microservices, message broker, remote storage or new backend. The modular boundaries are conceptual, not a mandate for a particular scene or script layout.

## Key decisions

- Keyboard and the assigned pad always remain eligible simultaneously. Action intents are independent of movement and of one another; combat design, not an input-wide lock, governs combinations.
- Each movement source is observed independently. The most recently meaningfully activated or changed **active** source wins; releases fall back to the most recently active remaining source. Ignore stick drift inside a tunable dead zone. For same-frame ties where ordering cannot be established, use a stable priority: stick, then D-pad, then keyboard. Preserve the chosen stick's continuous direction and magnitude; no eight-way snapping. These are architectural arbitration rules, not user-configurable controls.
- Disconnect of the assigned gamepad during active play pauses regardless of which device was last used. Reconnection clears the disconnect reason automatically; another independent pause, such as a manual pause with its overview, remains in force. Keyboard continuation clears the disconnect reason only. The session is retained in memory throughout.
- Define fixed, minimal menu entry defaults as Esc and gamepad Start/Menu. The exact menu navigation/confirm inputs remain a design gate; they must permit the required recovery and overview flows without adding a control settings screen.
- Distinguish the existing requirements from decisions clarified during architecture: engine, platform posture, arbitration, pause ownership, controller adoption, and menu entry defaults are architecture choices, not pre-existing code facts.

See [ADR 0001](09-architecture-decisions/0001-local-input-boundaries.md) for the trade-off and [runtime behavior](06-runtime-view.md) for edge cases.
