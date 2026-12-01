# org/dragonrider/willowledger/store

The three JDBC store implementations. All use Spring `JdbcTemplate`, a `DataSource` and a core `JdbcQueryBuilder` (lazily created in `getQueryBuilder()`, replaceable with `setQueryBuilder`).

## Files
- `TreasuryLedger`: feature store (RelicVault), extends `AbstractRelicVault`, annotated `@Repository`. Reads a feature then loads its custom properties and roles; mutating methods use `@Transactional`. Throws `FeatureNotFoundException`, `FeatureAlreadyExistException`, `GroupNotFoundException`. `createSchema()` creates the tables.
- `CustodyLedger`: property store (EstateScroll), extends `AbstractPropertyStore`, `@Repository`. `createProperty` stores name, type, value, description and fixed values (list string with brackets stripped). Throws `PropertyAlreadyExistException`.
- `AuditLedger`: event repository, extends `AbstractEventRepository`. `createSchema()` creates the audit table only if `JdbcUtils.isTableExist` says it is missing. `saveEvent` inserts an `Event` row; also hit-count and time-series queries.
- `package-info.java`: javadoc only.

## Subfolders
- `dto/`: `HitCountDto`.
- `rowmapper/`: ResultSet to object mappers.

## Gotchas
- `getJdbcTemplate()` throws `IllegalStateException` when no data source was set.
