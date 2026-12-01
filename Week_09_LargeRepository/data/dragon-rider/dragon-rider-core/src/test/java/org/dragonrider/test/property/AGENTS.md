# test/property

Tests for the property model and property stores (in-memory and JDBC).

## Key files
- `AbstractPropertyStoreJunitTest`: base class; `@Before` sets `testedStore = initPropertyStore()`; also holds a default `InMemoryRelicVault`. Subclasses supply the `PropertyStore`.
- `InMemoryPropertiesStoreTest`: in-memory store, loads `dragonrider.xml` and `invalid.xml`.
- `EstateLedgerTest`: JDBC property store; embedded DB from `classpath:schema-ddl.sql` + `ff-store.sql`.
- `EstateLedgerPrefixTest`: table-prefix variant using `ddl-prefix-schema.sql` + `ddl-prefix-data.sql` (tables `T_DRAGONRIDER_*_01`).
- `EstateLedgerSchemaTest`, `EstateLedgerErrorTest` (many mock-based error cases): standalone, no base class.
- `PropertyTest`, `PropertyFactoryTest`, `MultiValuedPropertyTest`: property types and factory.
- `CardinalPoint`: custom `Property<Point>` used as a test type.

## Gotchas
- Store tests run on in-memory HSQL via Spring `EmbeddedDatabaseBuilder`.
