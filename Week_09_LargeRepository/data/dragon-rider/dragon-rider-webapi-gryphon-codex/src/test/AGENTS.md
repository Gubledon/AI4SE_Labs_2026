# src/test

Tests for the Jersey 2 REST binding and HTTP stores.

## Subfolders
- `java/`: JUnit 4 tests (unit tests, `*TestIT` Jersey integration tests, embedded Grizzly test).
- `resources/`: XML fixtures (`dragon-rider.xml`, `spring-context.xml`, `test-WebApi-context.xml`).

## Notes
- Tests rely on `dragon-rider-test` (`AssertDragonRider`, `RelicVaultTestSupport`, `TestsDragonRiderConstants`).
- `*TestIT` classes extend Jersey's `JerseyTest` but, per the Surefire config in `pom.xml` (no failsafe plugin there), nothing here shows a separate IT phase; `RelicVaultHttpTest` instantiates `RelicVaultHttpTestIT` directly.
