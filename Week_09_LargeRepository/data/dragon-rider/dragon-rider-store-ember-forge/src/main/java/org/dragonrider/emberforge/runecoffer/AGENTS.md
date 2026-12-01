# org.dragonrider.emberforge.runecoffer

Hand-written JSR-107 (javax.cache) implementation on top of an `EmberForge` instance.

## Important files
- `EmberForgeCachingProviderImpl`: implements `CachingProvider`; holds the grid and a single `EmberForgeCachingManagerImpl`; `close()` closes the grid; `isSupported` always returns false.
- `EmberForgeCachingManagerImpl`: implements `CacheManager`. `createCache` forces `CacheAtomicityMode.TRANSACTIONAL` and calls `getOrCreateCache`. `getCacheNames` returns the two core cache names (`CACHENAME_FEATURES`, `CACHENAME_PROPERTIES`).

## Gotchas
- `getCache(name)` calls `createCache(name, null)`, which dereferences a null configuration (NullPointerException).
- `getClassLoader()` calls itself (infinite recursion).
- `enableManagement`, `enableStatistics`, `isClosed` and `unwrap` throw `UnsupportedOperationException`.
