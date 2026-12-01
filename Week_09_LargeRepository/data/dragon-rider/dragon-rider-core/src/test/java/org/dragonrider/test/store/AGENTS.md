# test/store

Tests for `RelicVault` (feature store) implementations: in-memory and JDBC.

## Key files
- `CoreRelicVaultTestSupport`: abstract contract suite (~100 tests: CRUD, roles, groups, toggle doctrine, custom properties). `@Before` creates `DragonRider`, calls abstract `initStore()`, sets `testedStore`. Tests mutate the store and restore state by hand, so they assume the fixture data (F1..F4, groups G0/G1).
- Subclasses: `InMemoryRelicVaultTest` (loads `dragonrider.xml`, `invalid.xml`), `JdbcFeatureDataSourceTest`, `RelicLedgerCoreTest` (JDBC, `schema-ddl.sql` + `ff-store.sql`), `RelicLedgerPrefixTest` (`ddl-prefix-*.sql`), `RelicLedgerXmlTest` (HSQL with schema only, data from XML).
- Standalone: `RelicLedgerSchemaTest` (named schema), `RelicLedgerErrorTest` (mock-based error paths), `RelicLedgerTestInvalidData` (`ff-invalidstore.sql`).

## Gotchas
- JDBC tests use embedded HSQL; `RelicLedgerXmlTest` only builds the schema.
- `RelicLedgerTestInvalidData` does not end in `Test`, so Surefire's default name patterns may skip it (not verified against the pom).
