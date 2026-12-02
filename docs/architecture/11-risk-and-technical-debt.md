# 11 — Risks and technical debt

| Risk / uncertainty | Impact | Mitigation or decision gate |
| --- | --- | --- |
| Empty codebase; hero gameplay and menus do not yet exist | Architecture and integration are proposals; reachability cannot be proven today. | Establish contracts with child issue owners and add end-to-end checks when components exist. |
| Godot/OS controller mapping, hot-plug or input timing differs by platform | Wrong buttons, missed reconnect or failure of same-frame registration. | Pin and validate engine version and each approved OS/controller family; measure receipt-to-intent timing before release. |
| Latest-source arbitration switches on stick jitter or simultaneous changes | Unexpected movement or direction jumps. | Meaningful-change dead zone, deterministic ties and active-source fallback; playtest thresholds and test releases. |
| Stale held states or presses around pause/disconnect | Stuck movement or unintended combat on resume. | Reconcile source states; clear lost pad, suppress queued actions and test pause/focus/reconnect interleavings. |
| Reconnect while manual pause is active | Automatically overriding user intent. | Clear only disconnect reason; communicate that the other pause still holds. Confirm against owner acceptance. |
| Physical key layout and hardware rollover | Some defaults may be awkward or combinations may not register. | Validate layouts and representative keyboards; clarify physical/logical mapping and tune defaults before freeze. |
| Gamepad replacement accepted as reconnect | Different controller could resume a session. | Explicit single-player first-available policy; no guarantee of physical identity. Revisit if identity becomes a requirement. |
| Overview diverges from mappings or becomes a settings UI | Inaccurate guidance or scope creep. | One authoritative catalog, automated coverage and read-only acceptance checks. |
| Unknown OS matrix, cost, staffing and numerical SLOs | Inability to estimate or assert release readiness. | Owner approves supported platforms, resource budget and measurable performance/release targets; avoid added service costs. |
| Documentation references absent project glossary | Terminology could diverge later. | Issue-specific domain terms are in [strategy](04-solution-strategy.md); reconcile with a future project glossary. |

Open decisions: exact Godot 4 patch and delivery tooling; approved desktop OS/driver/controller matrix; menu navigation and confirmation controls; physical versus logical key behavior; analog dead-zone/meaningful-change threshold; frame-rate and quantitative responsiveness targets; budget and staffing. None should be represented as already validated.
