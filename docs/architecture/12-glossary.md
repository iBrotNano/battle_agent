# 12 — Glossary

## Domain model

| Concept           | Meaning and relationship                                                                                                                                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Player            | The one person controlling one hero during a play session.                                                                                                                                                                           |
| Hero action       | A gameplay intent: depth/horizontal movement, jump, light attack, heavy attack, dodge, grab/throw or special. Combat decides whether an intent can take effect. Special has one fixed trigger per device, with hero-specific effect. |
| Movement source   | One independent source of directional intent: keyboard movement, gamepad D-pad or gamepad left stick. Depth is ground-plane movement, not jump.                                                                                      |
| Fixed binding     | The project-defined relationship between a physical control and a hero action; not player-editable. A catalog also supplies the overview.                                                                                            |
| Assigned gamepad  | The one standard gamepad currently accepted for this session. With none assigned, the first available supported pad is adopted; a replacement can satisfy reconnection. Physical identity is not promised.                           |
| Disconnect pause  | A session pause reason caused by losing the assigned gamepad during play. It is independent of a manual pause.                                                                                                                       |
| Controls overview | Optional read-only presentation of all fixed bindings, reachable from start and pause; it is not a settings screen.                                                                                                                  |
