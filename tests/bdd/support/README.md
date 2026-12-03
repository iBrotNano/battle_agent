# Shared test support

Place runner setup, shared fixtures, and test adapters here after a runner is
selected. Support code may synthesize keyboard/gamepad events or connection
changes only at the device boundary. Assertions should observe public
application behavior, not test-only replicas of production rules.

Keep platform-specific controller reporting out of simulated tests; those checks
belong in [`../manual/`](../manual/).
