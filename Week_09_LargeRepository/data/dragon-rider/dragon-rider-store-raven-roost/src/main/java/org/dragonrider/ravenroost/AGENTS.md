# org/dragonrider/ravenroost

Shared initialization of the RavenRoost (Ehcache 2) `CacheManager` and the two named caches used by the stores.

## Files
- `DragonRiderRavenRoostWrapper.java`: final class. Constructors accept nothing (expects the RavenRoost XML config on the classpath), a `Configuration` object, or an XML classpath resource name (throws `IllegalArgumentException` if not found). `getCacheFeatures()` and `getCacheProperties()` lazily create the caches `dragonriderCacheFeatures` and `dragonriderCacheProperties` if absent. Used by `RelicVaultRavenRoost` and `PropertyStoreRavenRoost`.
- `DRAGONRIDERRavenRoostConstants.java`: cache names (same values as the wrapper's constants), `DEFAULT_TIME_TO_LIVE` and `DEFAULT_TIME_TO_IDLE` both 120 (the TTL javadoc says "one hour" but the value is 120). Private constructor.
- `package-info.java`: package javadoc.

## Gotchas
- Cache name constants are duplicated in the wrapper and in the constants class; keep them in sync.
- The TTL/idle constants are not referenced by the wrapper code seen here.
