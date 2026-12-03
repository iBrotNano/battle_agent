# Issue #63: acceptance test plan

Status: **harness scaffolded; scenarios planned, not implemented or passing**.
The repository currently has no Godot project, game, public input/session/UI
interface, test framework, or CI test command. These scenarios are not
executable tests and do not satisfy AC-63-18. The intended directory roles are
documented in [`../README.md`](../README.md). Once the application exposes its
real interfaces and a runner is selected, implement scenarios in
[`scenarios/`](scenarios/) using the project's Godot/GDScript test runner and
run them through its normal test command. Do not test a separate model of the
rules in place of the application. Simulate input and connection changes only
at the device boundary; observe hero intents, live session state and UI through
public application behavior. Combat effect assertions belong to child issues.

Sources: [issue requirements](../../docs/requirements/63.md),
[specification](../../docs/specs/63-fixed-keyboard-gamepad-controls.md),
[quality scenarios](../../docs/architecture/10-quality-requirements.md), and
[runtime contract](../../docs/architecture/06-runtime-view.md). The quality
document is under `docs/architecture/`.
The requirements link to `docs/glossary.md` is broken; the project glossary is
at `docs/architecture/12-glossary.md`.

## Reachability and combinations

1. **Keyboard defaults** — Given play starts without a pad or overview, when
   each of A, D, W, S, Left, Right, Up and Down is pressed separately, then
   the corresponding horizontal/depth movement is produced; W/S and the
   vertical arrows do not produce jump. When Space, J, K, Left Shift, E and Q
   are pressed separately, then respectively jump, light, heavy, dodge,
   grab/throw and special intents are produced. Release each between examples.
   FR-63-1–10, 30, 32–33; AC-63-1–3, 16, 18.
2. **Gamepad defaults** — Given an assigned supported pad, when each D-pad
   direction and each left-stick axis direction is used, then the corresponding
   movement occurs and vertical movement does not jump. When south, west,
   north, east, right shoulder and left shoulder are pressed separately, then
   respectively jump, light, heavy, dodge, grab/throw and special intents are
   produced. FR-63-11–19, 32–33; AC-63-4, 6, 18; NFR-63-4.
3. **Continuous stick** — Given an assigned pad, when the stick is moved to
   several non-cardinal angles and distinct magnitudes outside the configured
   dead zone, then movement preserves each direction and magnitude, including
   diagonals; a value inside the dead zone produces no stick movement. Do not
   assume a threshold before one is selected. FR-63-11; AC-63-5.
4. **Arbitration** — Given keyboard, D-pad and stick movement sources, when
   sources are activated or meaningfully changed in sequence, then the most
   recently changed active source wins, and on release the most recently active
   remaining source wins. Given simultaneous changes with indeterminate order,
   then stick wins over D-pad, which wins over keyboard. Opposites within each
   digital source cancel and digital diagonals have magnitude at most one.
   FR-63-20–22; AC-63-7–9; spec movement arbitration.
5. **Overlapping intents** — Given both devices are live, when a stick is held
   while each keyboard action is pressed, then movement and the action are
   simultaneously observable. Repeat movement plus every action on each device,
   and switch devices mid-play without restarting or opening a menu. Action
   registration is independent of combat's decision to apply effects.
   FR-63-20–22; AC-63-7–9.
6. **Action edges** — Given two device contributions for the same action, when
   one is released, then the action remains held and emits no aggregate release;
   releasing the last emits one release. Verify both release orders and
   independent simultaneous actions. Given a press and release between samples,
   then both edges are delivered. Check same-frame receipt-to-intent, sustained
   holds, rapid repeated taps and final release without stuck inputs.
   FR-63-20–22; AC-63-8–9; NFR-63-1–2; spec action aggregation.

## Session and overview

7. **Disconnect and continue** — Given an active session with an assigned pad,
   including when keyboard was used last, when that pad disconnects together
   with stale pad input, then simulation pauses before stale input advances
   combat, pad contributions are removed, and an understandable notice and
   keyboard continuation are usable. When keyboard continuation is chosen,
   only the disconnect reason clears and the same in-memory hero and combat
   state continues. FR-63-23–24, 26; AC-63-10–11; NFR-63-5.
8. **Reconnect and assignment** — Given disconnect pause, when a supported pad
   becomes available, then it is assigned, only the disconnect reason clears,
   and both devices become usable. Repeat after keyboard continuation; repeat
   while manually paused and verify that manual pause remains. Given no pad at
   startup, play is not paused; a later supported pad is adopted. Given an
   unassigned pad disconnects, no disconnect pause occurs. FR-63-20, 23–26;
   AC-63-7, 10–12; NFR-63-5.
9. **Pause and focus reconciliation** — Given a session pauses, resumes, loses
   its assigned pad or changes focus, when held device inputs are reconciled,
   then no discrete gameplay input from pause/recovery is queued or replayed,
   a fresh discrete press is required after resuming, and currently held valid
   movement can resume. Repeat cycles and verify no stuck or dropped actions.
   FR-63-21–26; NFR-63-1–2; spec pause/recovery boundaries.
10. **Optional read-only overview** — Given each origin (start screen and
    manually paused session), when the player opens the overview, then all
    keyboard/gamepad defaults and Xbox/PlayStation positional labels are
    displayed readably, agree with the catalog actually used for interpretation,
    and cannot be changed. Returning goes to the originating screen and does
    not resume manual pause. Attempt remapping through the available UI and
    verify no remapping or control settings flow exists. Given the overview is
    skipped, the player can start and reach all actions. FR-63-27–32;
    AC-63-13–18; NFR-63-3.

## Manual and release gates

- Simulated events cannot establish actual OS/controller reporting. On every
  owner-approved desktop OS, smoke-test supported Xbox-style and
  PlayStation-style controllers: positional face buttons and labels, both
  movement sources, hot-plug, loss and reconnection. Exercise representative
  keyboard layouts and rollover. The OS matrix, keyboard physical/logical
  interpretation and Godot patch release are still unapproved (NFR-63-4–5).
- Test human readability and perceived responsiveness; measure end-to-end
  latency on the selected release and target hardware. Instrument input receipt
  and intent registration by frame. Session duration, frame rate, numerical
  latency budget and hardware baseline are not yet approved (NFR-63-1–3).
- Review that the deliverable is single-player, uses no added services or new
  personal-data handling, and satisfies distribution/license and budget
  expectations. NFR-63-6–8 are scope/architecture or review constraints, not
  claims that can be fully verified by a single automated behavior test.

All 18 acceptance criteria and the corresponding quality scenarios remain
unverified until runnable tests or the indicated manual checks are completed.
