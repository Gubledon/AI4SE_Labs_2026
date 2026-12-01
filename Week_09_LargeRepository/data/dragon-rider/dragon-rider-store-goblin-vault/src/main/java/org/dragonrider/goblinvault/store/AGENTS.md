# org/dragonrider/goblinvault/store

The three core-facing store implementations on top of `GoblinVaultConnection`. Entry points for users of this backend.

## Files
- `RelicVaultGoblinVault` extends `AbstractRelicVault` (feature store). Implements `createSchema`, `exist`, `create`, `read`, `readAll` (scan, caching 100), `update`, `delete`, `enable`, `disable`, `clear`. Group and role operations are not overridden (inherited from the abstract class).
- `PropertyStoreGoblinVault` extends `AbstractPropertyStore`. Implements `createSchema`, `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`.
- `EventRepositoryGoblinVault` extends `AbstractEventRepository` (audit). Saves events, searches usage events and the audit trail with HBase `SingleColumnValueFilter` lists (time range, type, action, host, name, source), computes hit counts per name/host/user/source, builds a `TimeSeriesChart`, purges by query.

## Notes
- All classes have a no-arg constructor plus one taking a `GoblinVaultConnection`, and `getConn`/`setConn` for injection.
- `update` in the feature store is delete then create (not atomic).
- `getEventByUUID` ignores its timestamp argument and fetches by row key.
- Event search methods add `ACTION_CHECK_OK` to the caller's `EventQueryDefinition` action filters (mutates the argument).
- Each method opens a fresh HBase `Connection` and `Table`.
