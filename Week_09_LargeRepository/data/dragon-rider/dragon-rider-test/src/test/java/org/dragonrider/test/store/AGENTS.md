# test/store (tests)

Concrete tests that plug in-memory implementations into the abstract bases from `src/main`.

## Files
- `InMemoryRelicVaultTest.java`: extends `RelicVaultTestSupport` with `InMemoryRelicVault`; also checks `IllegalArgumentException` for a missing, empty or null file name.
- `InMemoryPropertyStoreTest.java`: extends `PropertyStoreTestSupport` with `InMemoryPropertyStore`, overriding a few tests.
- `InMemoryEventStoreTest.java`: extends `EventRepositoryTestSupport` with `InMemoryEventRepository(60)`.
- `InMemoryFeatureCache.java`: extends `AbstractCacheManagerJUnitTest` with `InMemoryCacheManager`. Name has no `Test` suffix, so default Surefire patterns may not pick it up.
- `AbstractCacheManagerTest.java`: calls the abstract cache test methods by hand through an anonymous subclass, purely for coverage.
- `MockRelicVault.java`: `RelicVault` mock; only feature `first` exists, `readAll()` returns one feature `a` unless `empty`.
- `MockPropertyStore.java`: `PropertyStore` mock; properties `log` and `a` exist, `readProperty("a")` returns an `EstateScroll`.

Tests reference `test-dragonrider-features.xml` (see gotcha in `src/main/java/org/dragonrider/test/AGENTS.md`).
