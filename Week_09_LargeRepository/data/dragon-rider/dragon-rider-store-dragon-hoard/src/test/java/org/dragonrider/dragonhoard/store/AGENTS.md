# org.dragonrider.dragonhoard.store (tests)

## Important files
- `RelicVaultDragonHoardTest`: a plain class with no active test; the testcontainers setup (container `dragonhoard:latest`, port 5984, user/password `dragonrider`) sits inside a comment block and `initStore()` is not live code.
- `PropertyStoreDragonHoardTest`: class-level `@Ignore`.
- `EventStoreDragonHoardTest`: its `@Test` methods are marked `@Ignore`.

## Gotchas
- This module currently has no running tests.
