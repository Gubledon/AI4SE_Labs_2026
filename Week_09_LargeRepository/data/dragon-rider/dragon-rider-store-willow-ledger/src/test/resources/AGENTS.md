# src/test/resources

Spring context and SQL fixtures for the JDBC tests.

## Files
- `applicationContext-jdbc-test.xml`: wires a `DragonRider` bean to `TreasuryLedger` with an embedded HSQL database, `DataSourceTransactionManager` and `tx:annotation-driven`. It loads `schema-ddl.sql` and `ff-store.sql`; `schema-ddl.sql` is not in this folder (presumably supplied by a core/test dependency, not verified). It also references hyphenated class names (`org.dragon-rider...`) that look like rename artifacts.
- `ff-store.sql`: sample feature, role and property rows.
- `schemanamed-ff-store.sql`: same style of data, inserted into `DRAGONRIDER.`-prefixed tables.
- `ddl-prefix-schema.sql`: creates `T_DRAGONRIDER_*_01` tables (features, roles, custom properties, properties, audit).
- `ddl-prefix-data.sql`: data for the prefixed tables.
