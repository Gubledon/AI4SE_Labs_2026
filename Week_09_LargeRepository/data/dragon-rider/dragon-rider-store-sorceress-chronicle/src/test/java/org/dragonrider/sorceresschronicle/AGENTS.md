# org/dragonrider/sorceresschronicle (tests)

## Files
- `SorceressChronicleTest.java`: `@Ignore`d ("embedded ... KO"). Starts the cassandra-unit embedded server (15000 ms timeout), connects to 127.0.0.1:9142, and exercises constants, mapper, query builder and connection.
- `RelicVaultSorceressChronicleTest.java`: `@Ignore`d; extends `RelicVaultTestSupport`; creates schema, clears, imports `dragonrider.xml` into `RelicVaultSorceressChronicle`.
- `PropertyStoreSorceressChronicleTest.java`, `EventRepositorySorceressChronicleTest.java`: matching tests for the other two stores (not read in detail).

## Gotchas
- Embedded server port 9142 differs from the driver default 9042.
