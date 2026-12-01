# src/test/resources

## Files
- `dragon-rider.xml`: sample feature/property definitions for tests.
- `sorceress-chronicle-test-queries.sql`: scratch CQL notes (describe tables, inserts into features, updates, index creation, audit time-range query, unrelated examples such as `latest_temperatures`). Not executed by tests.

## Gotchas
- The scratch script uses column names (`FEAT_UID`, `CUSTOM_PROPERTIES`) and the keyspace `dragon-rider` that do not match the schema built in Java (`UID`, `PROPERTIES`, `dragonrider`).
