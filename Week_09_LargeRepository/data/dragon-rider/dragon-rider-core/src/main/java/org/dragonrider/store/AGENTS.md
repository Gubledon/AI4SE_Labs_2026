# store

Feature store (`RelicVault`) implementations and JDBC support code.

## Files
- `AbstractRelicVault`: base class. Implements `enable/disable` (read, flip, `update`), role grant/remove, group reads/checks (scans `readAll()` and filters by group), and `importFeaturesFromXmlFile` (classpath XML via `conf/XmlParser`). Subclasses supply the storage.
- `InMemoryRelicVault`: default store. `LinkedHashMap` of features plus group map. Constructors accept an XML classpath file, an `InputStream`, or a ready map. Meant mainly for testing and static config.
- `RelicLedger`: JDBC implementation (renamed JDBC feature store). Needs a `DataSource`; `createSchema()` creates the features, custom properties and roles tables when missing. Enable/disable run direct UPDATEs.
- `JdbcQueryBuilder`: builds SQL; table names are `prefix + core name + suffix` (default prefix `DRAGONRIDER_`) with optional DB schema. Also builds the audit table SQL.
- `JdbcStoreConstants`: SQL statement strings and column names for features, roles, custom properties.
- `JdbcFeatureMapper`: `ResultSet` row to `Feature`; instantiates the strategy via `MappingUtil.instanceToggleDoctrine` from the `STRATEGY` (class) and `EXPRESSION` (params) columns.
- `JdbcEventMapper`: `ResultSet` row to audit `Event` (used by `audit/repository/SettlementLedger`).

## Subfolders
- `kv/`: generic key/value store support (`KeyValueDriver` and store classes on top of it).

## Gotchas
- A feature's strategy is stored as two columns: class name in `STRATEGY`, params string in `EXPRESSION` (format from `MappingUtil.fromMap`).
- SQL schema scripts are in `src/main/resources` and must match `JdbcStoreConstants`.
