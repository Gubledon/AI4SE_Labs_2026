# test/utils

Tests for utility classes plus the JDBC test helpers shared by other packages.

## Helpers (not tests)
- `JdbcTestHelper`: `createInMemoryHQLDataSource()` (DBCP `BasicDataSource`, driver `org.hsqldb.jdbcDriver`, url `jdbc:hsqldb:mem:.`, user `sa`) and `initDBSchema(ds, dropTable)`, which runs `src/main/resources/schema-drop.sql` (optional), `src/main/resources/schema-ddl.sql`, then `src/test/resources/ff-store.sql`.
- `SqlScriptRunner`: runs SQL scripts from a `Reader` on a `Connection`.

## Tests
- `FeatureJsonMarshallTest` (uses `TestConstantsDragonRider`, `dragonrider.xml`, `test-strategy-officehour.xml`), `GenerationUtilTest`, `MappingUtilsTest`, `IOUtilsTest`, `UtilTest`, `ExceptionsTest`.

## Gotchas
- `JdbcTestHelper` uses relative file paths (`src/main/resources/...`), so it only works when run from the `dragon-rider-core` module directory.
