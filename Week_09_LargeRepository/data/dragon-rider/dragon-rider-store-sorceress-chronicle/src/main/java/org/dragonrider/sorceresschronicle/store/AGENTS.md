# org/dragonrider/sorceresschronicle/store

Store implementations on Cassandra. Entry points of the module; each takes a `SorceressChronicleConnection` (constructor or setter) and lazily builds a `SorceressChronicleQueryBuilder`.

## Files
- `RelicVaultSorceressChronicle.java`: feature store, extends `AbstractRelicVault`. `createSchema()` creates the `features` table and a secondary index on group name if missing. `exist` uses a `COUNT(*)` query; `enable`/`disable` run dedicated CQL; `create` serialises custom properties to JSON and the toggle doctrine via `JsonUtils`. Javadoc contains Cassandra data-modelling notes.
- `PropertyStoreSorceressChronicle.java`: property store, extends `AbstractPropertyStore`. `createSchema()` creates the `properties` table; stores name, type, string value, description and fixed values (set of strings); reads map via `SorceressChronicleMapper.mapProperty`.
- `EventRepositorySorceressChronicle.java`: audit repository, extends `AbstractEventRepository`. `createSchema()` creates the `audit` table; `saveEvent` inserts the event with an optional TTL (`ttl`, default -1 meaning none). Javadoc says "not implemented yet" although `saveEvent` is implemented.
