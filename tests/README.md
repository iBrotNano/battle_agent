# Test harness

This directory is the home for automated and manual verification. The current
scaffold is intentionally framework-neutral: the repository does not yet contain
a Godot project or application interfaces, so no runner, dependencies, or CI
command can be configured or verified yet.

## Layout

| Path | Purpose |
| --- | --- |
| [`bdd/README.md`](bdd/README.md) | Acceptance plan and traceability to issue #63 requirements. |
| [`bdd/scenarios/`](bdd/scenarios/) | Executable acceptance scenarios against public application behavior once a runner and app exist. |
| [`bdd/support/`](bdd/support/) | Shared test setup and device-boundary helpers; never a second implementation of game rules. |
| [`bdd/manual/`](bdd/manual/) | Checks requiring real controllers, supported desktop OSes, or target hardware. |

## Adoption order

1. Add the Godot application and its public input/session/UI seams.
2. Select and pin a Godot-compatible test runner and document one standard
   command for running it.
3. Implement scenarios in `bdd/scenarios/` against actual application behavior;
   simulate device events only at the device boundary.
4. Add CI execution and record hardware/manual results separately.

Until then, the acceptance plan is traceability, not test coverage. Do not add a
parallel rules model or claim acceptance criteria pass based on this scaffold.
