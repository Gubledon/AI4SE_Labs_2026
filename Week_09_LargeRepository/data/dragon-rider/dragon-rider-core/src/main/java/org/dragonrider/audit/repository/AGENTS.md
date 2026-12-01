# audit/repository

Storage and querying of audit `Event`s.

## Files
- `EventRepository`: interface. `saveEvent`, `getEventByUUID`, `createSchema`, usage hit counts and Pie/Bar/TimeSeries charts for features, hosts, users and sources, `searchFeatureUsageEvents`, `getAuditTrail`, purge methods. All queries take an `EventQueryDefinition`.
- `AbstractEventRepository`: shared logic for implementations.
- `InMemoryEventRepository`: default. Three `ConcurrentHashMap`s keyed by day (`YYYYMMDD`): check-on events, check-off events, and audit-trail events (everything else). Capacity per series defaults to 100000.
- `SettlementLedger`: JDBC repository (table `DRAGONRIDER_AUDIT`, built with `store/JdbcQueryBuilder`, rows mapped by `store/JdbcEventMapper`). Created with a `DataSource`.

## Gotchas
- `SettlementLedger.saveEvent` builds its INSERT dynamically (optional columns user/value/keys) and has a `FIXME Stop dynamic query`. Its class javadoc wrongly says "in memory".
- Key/value event repository lives in `store/kv/KeyValueEventRepository` (its query methods return null).
