# 02 — Constraints

- The [requirements](../requirements/63.md) fix the complete keyboard and positional gamepad defaults, one special trigger per hero, free analog direction, simultaneous devices and action combinations subject to combat rules. Defaults may be adjusted by the project before prototype freeze, but never by the player.
- Single player, at most one assigned active gamepad; standard Xbox-style and PlayStation-style controllers only. Touch, remapping, presets, accessibility-specific controls, local multiplayer, and combat button prompts are excluded.
- Use a local, single-process **Godot 4** game with **GDScript**, as clarified for this design. Exact Godot release and supported desktop operating systems are not yet selected. Godot's platform/controller behavior must be validated rather than presumed.
- No separate business deadline beyond the prototype milestone. No explicit monetary budget, staff capacity, frame-rate target, or availability objective was provided. Favor existing engine capabilities and no additional services or licensing costs; validate delivery cost with the owner before committing.
- No new privacy, security or regulatory obligations are introduced by this change (NFR-63-7); existing project and platform obligations still apply. The repository includes a license; verify it and dependency licenses before distribution.
- No requirements for persistence across crashes, process exit, machine failure, cloud sync, or cross-device play. Disconnect protection concerns the running session, not a new save system.
