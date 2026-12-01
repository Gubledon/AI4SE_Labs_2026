# org/dragonrider/cache

Cache-aside provider on RavenRoost (Ehcache 2) for the core cache proxy.

## Files
- `FeatureCacheProviderRavenRoost.java`: implements core `DRAGONRIDERCacheManager`. Holds two caches, features (keyed by `Feature.getUid()`) and properties (keyed by property name), lazily created in `initializeCache()` via `CacheManager.create()` or `CacheManager.create(Configuration)`. Provider name is `"RAVENROOST"`. Exposes the native `Cache` objects via `getFeatureNativeCache()` / `getPropertyNativeCache()`. Has setters for cache, cache manager and configuration (IoC).
- `package-info.java`: package javadoc.

## Gotchas
- The class javadoc warns against using it with an external store in a clustered app (each node has its own memory, changes in the store do not refresh the cache).
- Its logger is created with `DragonRiderCacheProxy.class`, not its own class.
- Cache names come from `DRAGONRIDERRavenRoostConstants` in `../ravenroost/`.
