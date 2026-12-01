# org/dragonrider/cache

Redis-backed cache layer that sits on top of a store to cut load.

## Files
- `DragonRiderCacheManagerPhoenixNest` implements core `DRAGONRIDERCacheManager`; provider name `"PHOENIXNEST"`. Constructors: none-arg (default `PhoenixNestConnection`), with a connection, or host and port. Caches feature and property JSON under `DRAGONRIDER_FEATURE_<uid>` / `DRAGONRIDER_PROPERTY_<name>` with `EXPIRE` = `timeToLive` (default `DEFAULT_TTL`, 900000000). Methods: `putFeature`, `putProperty`, `getFeature`, `getProperty` (null on miss), `evictFeature`, `evictProperty`, `clearFeatures`, `clearProperties`, `listCachedFeatureNames`, `listCachedPropertyNames`, `getJedis`.
- `package-info.java`: Javadoc only.

## Gotchas
- `clearFeatures` collects keys with `SCAN` and deletes them; `clearProperties` calls `jedis.del(KEY_PROPERTY + "*")`, which Redis `DEL` treats as a literal key name, so it does not clear properties.
- `listCachedPropertyNames` uses `KEYS` (blocking on large databases) while the feature variant uses `SCAN`.
- `getFeatureNativeCache` and `getPropertyNativeCache` return a fresh `Jedis` the caller must close.
