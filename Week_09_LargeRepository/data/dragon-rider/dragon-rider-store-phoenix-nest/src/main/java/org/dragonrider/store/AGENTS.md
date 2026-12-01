# org/dragonrider/store

Core-facing Redis store implementations. Each takes a `PhoenixNestConnection` (or host/port, optionally password and an XML file to import at startup) and exposes `getPhoenixNestConnection()`.

## Files
- `RelicVaultPhoenixNest` extends `AbstractRelicVault`. A feature is one JSON string (`FeatureJsonParser.parseFeature` to read) plus its uid in set `DRAGONRIDER_FEATURE_MAP`. `create` adds to the set and persists the key (no TTL); `update` rewrites the JSON; `enable`/`disable`/role/group changes are read-modify-write through `update`. Groups are not stored separately: `readGroup`, `existGroup`, `readAllGroups`, `enableGroup`, `disableGroup` call `readAll()` and filter on the feature's group field.
- `PropertyStorePhoenixNest` extends `AbstractPropertyStore`. Property JSON under `DRAGONRIDER_PROPERTY_<name>` plus set `DRAGONRIDER_PROPERTY_MAP`; parsed with `PropertyJsonParser`.
- `EventRepositoryPhoenixNest` extends `AbstractEventRepository`. `saveEvent` sets the event uuid to its timestamp and writes Jackson JSON into the day's sorted set (`zadd`, score = timestamp). `getEventByUUID(uuid, timestamp)` searches the window timestamp +/- 100 ms (max 10 hits) and matches on timestamp. `UPPER_LIMIT` is 50000. Unknown JSON fields are ignored when reading.
- `package-info.java`: Javadoc only.

## Gotchas
- Group operations load every feature: cost grows with the number of features.
- Two events with the same millisecond timestamp and day set share a uuid.
- Every method opens a pooled `Jedis` and closes it in `finally`.
