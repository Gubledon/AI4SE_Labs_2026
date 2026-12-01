# test/cache

Tests for the cache layer around stores.

## Files
- `InMemoryCacheTest`: extends `store/CoreRelicVaultTestSupport`, so the whole store contract is run against a cached store.
- `CacheProxyTest`, `CacheProxyWithPollingTest`: cache proxy behaviour, the latter with polling refresh. Both load `dragonrider.xml`.
