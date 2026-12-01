# dragon-rider-store-sorceress-chronicle

Maven module (jar, parent `dragon-rider-parent` 1.8.3). Persists features, properties and audit events in Apache Cassandra ("SorceressChronicle" = renamed Cassandra), using CQL through the DataStax Java driver.

## Backend
- Technology: Cassandra via `com.datastax.cassandra:cassandra-driver-core` 3.5.1 (compile scope). Default native port 9042, default host 127.0.0.1, default keyspace `dragonrider`, replication factor 3 (SimpleStrategy).
- Tests use `org.cassandraunit:cassandra-unit` 3.0.0.1 (embedded server), junit, logback, `dragon-rider-test`.
- A commented-out `cassandra-maven-plugin` block sits in the pom.

## Files
- `pom.xml`: deps above plus `dragon-rider-core` and `dragon-rider-utils-json`.
- `.toDelete`: empty marker file (0 bytes). Presumably flags the module as a deletion candidate; nothing in the code references it.

## Subfolders
- `src/`: main code, CQL resource and tests.

## Connection to dragon-rider-core
- `RelicVaultSorceressChronicle` extends `AbstractRelicVault`.
- `PropertyStoreSorceressChronicle` extends `AbstractPropertyStore`.
- `EventRepositorySorceressChronicle` extends `AbstractEventRepository`.

## Gotchas
- All the integration tests are `@Ignore`d with the comment "embedded ... KO"; the module is effectively untested in a build.
- Tables: `features`, `properties`, `audit`; the enable flag is stored as int 1/0.
