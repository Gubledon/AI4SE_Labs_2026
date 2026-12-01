# org/dragonrider/test/store

Tests for `TreasuryLedger`, `CustodyLedger` and `AuditLedger` against embedded HSQLDB. Most extend the shared suites `RelicVaultTestSupport`, `PropertyStoreTestSupport`, `EventRepositoryTestSupport` from `dragon-rider-test`.

## Files
- `WillowLedgerRelicVaultTest`, `WillowLedgerPropertyStoreTest`, `WillowLedgerEventRepositoryTest`: standard suites per store.
- `WillowLedgerRelicVaultTestInitXml`: feature store initialised from an XML file.
- `WillowLedgerRelicVaultPrefixTest`, `WillowLedgerPropertyStorePrefixTest`: use `new JdbcQueryBuilder("T_DRAGONRIDER_", "_01")` with `ddl-prefix-schema.sql` and `ddl-prefix-data.sql`.
- `WillowLedgerEmbedDataSourceStoreTest`: store with an embedded data source.
- `WillowLedgerXMLDataSourceStoreTest`: Spring runner, loads `classpath:*applicationContext-jdbc-test.xml`.
- `WillowLedgerStoresCreateSchema`: checks `createSchema()` creates features/roles/custom-properties tables and honours `setDbSchema("DRAGONRIDER")` (schemas `DRAGONRIDER`, `DRAGONRIDER_2` created first).
- `TestWillowLedgerErrors`: expects `IllegalStateException` from `getJdbcTemplate()` without a data source.
