# org/dragonrider/cache

JSR-107 backed cache manager used both as a standalone cache provider and as the storage engine of the stores.

## Files
- `DragonRiderRuneCofferManager.java`: implements core `DRAGONRIDERCacheManager`. Creates two JCache caches, `dragonriderFeatures` (`Cache<String, Feature>`) and `dragonriderProperties` (`Cache<String, Property>`), via `CacheManager.createCache` with `MutableConfiguration` (store-by-value true, statistics off). Constructors: no-arg (lazy), `CachingProvider`, or provider class name (resolved by `Caching.getCachingProvider(name)`; null name uses the single provider on the classpath; a RuntimeException yields a null provider). Config methods `getFeatureCacheConfiguration()`, `getPropertyCacheConfiguration()` and `initCachingProvider()` are protected to be overridden. Has `getNativeCache()` and `getCacheProviderName()` (`"runecoffer:<cache>:<provider>"`).
- `package-info.java`: package javadoc.

## Gotchas
- A no-arg instance has no provider: `getCachingProvider()` throws `IllegalStateException`, and `getCacheManager()` throws `IllegalArgumentException` when not initialized.
- `listCachedFeatureNames()` / `listCachedPropertyNames()` iterate the whole cache.
