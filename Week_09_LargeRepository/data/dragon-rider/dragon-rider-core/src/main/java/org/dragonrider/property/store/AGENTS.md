# property/store

Storage for properties.

## Files
- `PropertyStore`: interface. `existProperty`, `createProperty`, `readProperty` (also with default), `updateProperty` (by name+string or by `Property`), `deleteProperty`, `readAllProperties`, `listPropertyNames`, `isEmpty`, `clear`, `createSchema`.
- `AbstractPropertyStore`: shared logic: `importPropertiesFromXmlFile`, `importProperties`, `updateProperty`, `readProperty(name, default)`, `toJson`, no-op `createSchema`.
- `InMemoryPropertyStore`: default store of `DragonRider`. Can load from an XML file on the classpath.
- `EstateLedger`: JDBC property store (renamed JDBC class). Built from a `DataSource` (optionally plus an XML file). Uses `store/JdbcQueryBuilder` and tables `DRAGONRIDER_PROPERTIES` / `DRAGONRIDER_CUSTOM_PROPERTIES`.
- `JdbcPropertyMapper`: maps `ResultSet` rows to `Property` objects. Also used by `store/RelicLedger` for feature custom properties.

Key/value variant: `store/kv/KeyValuePropertyStore`. Cache and audit decorators: `cache/DragonRiderCacheProxy`, `audit/proxy/PropertyStoreAuditProxy`.
