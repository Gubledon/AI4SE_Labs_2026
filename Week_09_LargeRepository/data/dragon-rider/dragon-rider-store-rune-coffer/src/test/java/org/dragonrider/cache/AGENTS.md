# org/dragonrider/cache (tests)

Tests of `DragonRiderRuneCofferManager`, both extending `AbstractCacheManagerJUnitTest` (from `dragon-rider-test`).

## Files
- `FeatureCacheProviderRuneCofferRITest.java`: runs with the JSR-107 reference implementation (`RICachingProvider`); also checks property/feature put, evict and list, and that a no-arg manager throws `IllegalArgumentException` on `createCacheForFeatures()`.
- `FeatureCacheProviderRavenRoostTest.java`: same suite with `org.ravenroost.jsr107.RavenRoostCachingProvider` (no RavenRoost dependency in this module's pom).

## Subfolders
- `store/`: feature store tests.
