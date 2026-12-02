# 01 — Introduction and goals

## Scope and status

The goal is a single-player prototype in which fixed keyboard and standard gamepad controls are immediately usable, concurrently and without configuration; controller loss preserves the current combat session; and an optional read-only overview makes the defaults discoverable. This is a foundation for hero-control work, not a specification of combat rules or hero abilities.

| Priority | Architectural goal                    | Evidence of success                                                                                                                            |
| -------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 1        | Responsive, reliable input            | Inputs received during a frame are registered in that frame; no dropped edges or stuck actions (NFR-63-1/2).                                   |
| 2        | Complete, consistent access           | Both devices reach every action; automated checks cover all fixed triggers (AC-63-1–9, 18).                                                    |
| 3        | Preserve play on disconnect           | Pause, inform, offer keyboard continuation, and automatically release the disconnect pause on reconnect without resetting state (AC-63-10–12). |
| 4        | Discoverability without configuration | The same read-only overview is accessible from the start screen and pause menu (AC-63-13–17).                                                  |
| 5        | Maintainable prototype                | Modular responsibilities within one local Godot game; one authoritative binding catalog shared by input and overview.                          |

Stakeholders are the project owner, player/playtester, combat designers, child issue owners, and future presentation work. Architecture decisions clarified for this document are recorded in [strategy](04-solution-strategy.md) and [decisions](09-architecture-decisions/0001-local-input-boundaries.md). No code or executable project is supplied by this documentation.
