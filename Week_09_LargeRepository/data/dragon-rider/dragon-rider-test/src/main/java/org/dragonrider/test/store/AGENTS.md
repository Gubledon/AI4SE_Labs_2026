# test/store

Test support for feature stores (RelicVault implementations).

## Files
- `RelicVaultTestSupport.java`: abstract JUnit base. `setUp()` builds a `DragonRider` with the store from abstract `initStore()`, exposes it as `testedStore` and wraps it in an `AssertDragonRider` (pause from `enablePause()`). Holds a reference `InMemoryRelicVault` loaded from `TEST_FEATURES_FILE`. Shared tests cover feature CRUD, groups, roles, custom properties, `ToggleDoctrine` and `PonderationStrategy`; exceptions such as `FeatureNotFoundException`, `GroupNotFoundException`.
- `package-info.java`: package docs ("SuperClasses to test features stores").

Example subclass: `InMemoryRelicVaultTest` in `src/test`. Any new store implementation should extend this class to run the same suite.
