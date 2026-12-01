# org/dragonrider/phoenixnest

Shared connection and key naming for the Redis stores.

## Files
- `PhoenixNestConnection`: holds host (default `Protocol.DEFAULT_HOST`), port (field named `redisport`), optional password, SSL flag, pool max total (8) and timeout. `getJedis()` lazily builds a `JedisPool` (or uses a `Pool<Jedis>` passed in, such as a `JedisSentinelPool`) and returns a pooled `Jedis`; callers must close it. `destroyPool()` for cleanup. `getPhoenixNestPassword` is `@Deprecated`.
- `PhoenixNestContants` (sic): key prefixes `DRAGONRIDER_FEATURE_`, `DRAGONRIDER_PROPERTY_`, `DRAGONRIDER_EVENT_`, set names `DRAGONRIDER_FEATURE_MAP`, `DRAGONRIDER_PROPERTY_MAP`, marker `AUDITRAIL`, and `DEFAULT_TTL`.
- `package-info.java`: Javadoc only.

## Gotchas
- The 4-arg constructor `(host, port, password, ssl)` sets `ssl` after delegating, fine, but `phoenixnestPoolMaxTotal` is stored and never applied to the `JedisPoolConfig` in `getJedis()`.
