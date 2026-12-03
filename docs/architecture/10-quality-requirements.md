# 10 — Quality requirements and verification

| Quality scenario | Verification / traceability |
| --- | --- |
| Every fixed keyboard and gamepad trigger produces its corresponding action | Automated per-binding reachability checks including both movement alternatives and special; compare overview with catalog. FR-63-1–19, 27, 31–33; AC-63-1–6, 13–18. |
| W/S and stick vertical move on depth plane, not jump; analog directions are continuous | Automated direction and separation checks at multiple non-cardinal angles and magnitudes; manual stick feel tests. FR-63-2, 11; AC-63-2, 5. |
| Devices remain live and actions can overlap | Automated simultaneous stick movement/keyboard attack and movement plus each action; overlapping holds, releases, opposing directions, tie resolution, fallback and rapid taps. Combat restrictions are explicitly separated from registration. FR-63-20–22; AC-63-7–9. |
| Assigned pad disappears during combat | Integration test verifies pause before further combat progress, visible notice, keyboard continuation, reconnect auto-clearing disconnect reason, state unchanged and no stuck/replayed action. Test keyboard-first continuation followed by reconnect, and reconnect under manual pause. FR-63-23–26; AC-63-10–12. |
| Controls overview is discoverable and read-only | Test start and pause origins, complete keyboard/gamepad rows, back navigation, no editing, and skipping it. FR-63-27–30; AC-63-13–17. |
| Register input in the frame it is received | Instrument device receipt and intent registration by frame; test short taps, sustained input and release. Measure end-to-end response with selected Godot version and target hardware. NFR-63-1/2. |
| Standard devices work without restart | Manual hardware test on approved desktop OS matrix using both Xbox-style and PlayStation-style devices, with connection, disconnection, positional button labels, stick and D-pad. NFR-63-4/5. |
| Local prototype remains affordable and operable | Reproducible build and local tests, no new service dependency, reviewed distribution/license costs. NFR-63-6–8; budget is not quantified. |

Frame-rate, numerical latency budget, session duration, hardware baseline, OS support matrix and measurable availability targets were not specified. Owner approval is required before claiming quantitative performance or platform coverage. Automated reachability alone does not establish physical gamepad compatibility or combat effects implemented by child issues.

## Verification status for issue 63

The scenarios above describe intended verification, not completed coverage. At
planning time there is no executable Godot project, public application seam,
test framework, standard test command, or CI workflow in this repository. A
framework-neutral [test harness scaffold](../../tests/README.md) now separates
planned automated scenarios, shared support, and manual checks. The [BDD
acceptance plan](../../tests/bdd/README.md) maps the issue criteria,
requirements, specification, and quality scenarios to proposed tests and manual
gates. None of those scenarios has been run; in particular, AC-63-18 remains
unmet. Implement runnable GDScript acceptance tests against the actual game once
its public device-to-intent and session/UI paths exist, using the project's
chosen runner and normal automated workflow. Godot 4 fits the documented stack;
the test framework and CI command cannot be selected from existing conventions
because none exist yet. Do not treat the scaffold or plan as executable coverage.
