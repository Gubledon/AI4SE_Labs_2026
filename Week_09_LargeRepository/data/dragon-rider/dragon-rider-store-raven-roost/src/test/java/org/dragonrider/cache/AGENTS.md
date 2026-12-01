# org/dragonrider/cache (tests)

Tests for `FeatureCacheProviderRavenRoost` and the RavenRoost `CacheManager` setup.

## Files
- `RavenRoostCacheProviderTest.java`: extends `RelicVaultTestSupport` (from `dragon-rider-test`); wraps an `InMemoryRelicVault` and `InMemoryPropertyStore` (loaded from `test-ravenroostProvider.xml`) in a `DragonRiderCacheProxy` with a `FeatureCacheProviderRavenRoost`; clears the native cache after each test.
- `RavenRoostCacheProviderBisTest.java`, `RavenRoostCacheManagerTest.java`, `RavenRoostCacheManagerTest2.java`: further cache provider / cache manager tests (not read in detail).
