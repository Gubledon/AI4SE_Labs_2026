# dragon-rider-store-phoenix-nest

Maven module (jar, parent `dragon-rider-parent` 1.8.3) that persists features, properties and audit events in "PhoenixNest", which is Redis renamed: the client is Jedis 3.2.0 (`redis.clients:jedis`). It also provides a Redis-based cache manager that sits on top of other stores.

## Files
- `pom.xml`: depends on `dragon-rider-core`, `dragon-rider-utils-json`, `jedis`, `jansi`; test deps `dragon-rider-test`, junit, logback. Runs a throwaway Redis during integration tests through `redis-maven-plugin` (`run` in pre-integration-test, `shutdown` in post-integration-test; property `phoenix-nest-forked`=true) and uses `maven-failsafe-plugin`. Compiles for Java 1.8. No README.

## Subfolders
- `src/main/java`: packages `org.dragonrider.cache`, `org.dragonrider.phoenixnest`, `org.dragonrider.store`.
- `src/test`: `*TestIT` integration tests (all currently `@Ignore`d) and resources.

## Core integration
- `RelicVaultPhoenixNest` extends `AbstractRelicVault`.
- `PropertyStorePhoenixNest` extends `AbstractPropertyStore`.
- `EventRepositoryPhoenixNest` extends `AbstractEventRepository`.
- `DragonRiderCacheManagerPhoenixNest` implements `DRAGONRIDERCacheManager`.

## Redis data model (from `PhoenixNestContants`)
- Feature: string key `DRAGONRIDER_FEATURE_<uid>` holding feature JSON, plus set `DRAGONRIDER_FEATURE_MAP` of uids.
- Property: `DRAGONRIDER_PROPERTY_<name>` JSON plus set `DRAGONRIDER_PROPERTY_MAP`.
- Events: sorted sets named `DRAGONRIDER_EVENT_[AUDITRAIL_]yyyyMMdd`, scored by timestamp.

## Gotchas
- The constants class is spelled `PhoenixNestContants` (typo kept).
- No schema: `createSchema()` in the event repository is a no-op.
