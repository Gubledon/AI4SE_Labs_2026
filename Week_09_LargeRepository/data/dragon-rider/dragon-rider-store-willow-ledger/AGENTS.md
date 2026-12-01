# dragon-rider-store-willow-ledger

Maven module (jar, parent `dragon-rider-parent` 1.8.3): the relational (RDBMS over JDBC) backend for dragon-rider, built on Spring JDBC (`spring-jdbc`, `spring-context`). Stores features, roles, custom properties, properties and audit events in SQL tables. Tests run on embedded HSQLDB.

## Files
- `pom.xml`: depends on `dragon-rider-core`, spring-jdbc, spring-context. Test scope: `dragon-rider-test`, junit, hsqldb, spring-test, logback, jcl-over-slf4j. No README in this module.

## Subfolders
- `src/`: sources and tests.

## Core integration
- `TreasuryLedger` extends `AbstractRelicVault` (feature store).
- `CustodyLedger` extends `AbstractPropertyStore` (property store).
- `AuditLedger` extends `AbstractEventRepository` (event/audit repository).
- SQL text, table names and column constants come from core `org.dragonrider.store.JdbcQueryBuilder` and `JdbcStoreConstants`; `JdbcUtils`, `MappingUtil` also come from core.

## Gotchas
- All three stores need a `DataSource` (`setDataSource`, marked `@Required`); `getJdbcTemplate()` throws `IllegalStateException` without one.
- Table prefix/suffix and DB schema are set on `JdbcQueryBuilder` (`new JdbcQueryBuilder("T_DRAGONRIDER_", "_01")`, `setDbSchema(..)`).
