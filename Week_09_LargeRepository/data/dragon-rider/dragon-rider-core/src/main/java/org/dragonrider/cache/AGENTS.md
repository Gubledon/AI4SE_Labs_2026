# cache

Optional cache layer in front of the feature store and property store, installed with `DragonRider.cache(DRAGONRIDERCacheManager)`.

## Files
- `DRAGONRIDERCacheManager`: interface. `putFeature/getFeature/evictFeature/clearFeatures`, same for properties, `listCachedFeatureNames/listCachedPropertyNames`, `getFeatureNativeCache/getPropertyNativeCache`, `getCacheProviderName`. Other modules implement it for distributed caches.
- `DragonRiderCacheProxy`: implements both `RelicVault` and `PropertyStore`. Reads check the cache first and fill it on a miss. Writes (`enable`, `disable`, ...) go to the target store, then evict (or put, for `create`). `startPolling(delay)` / `stopPolling()` control the refresher.
- `InMemoryCacheManager`: default implementation using two `WeakHashMap`s of `InMemoryCacheEntry`. Provider name `InMemory`, cache name `dragonrider-cache`.
- `InMemoryCacheEntry<T>`: value plus time-to-live (`DEFAULT_TTL = 3600`).
- `Store2CachePollingScheduler`: single daemon thread (`DragonRider_Store2CachePollingWorker`), `scheduleWithFixedDelay`, default delay 10000 ms.
- `Store2CachePollingWorker`: Runnable that reloads store content into the cache.

## Gotchas
- The in-memory cache is per JVM. Its own javadoc warns not to use it with a shared external store in a cluster, because changes made on other nodes will not evict it.
- `DragonRider.getCacheProxy()` returns the proxy only when it is directly the store (or behind the audit proxy).
