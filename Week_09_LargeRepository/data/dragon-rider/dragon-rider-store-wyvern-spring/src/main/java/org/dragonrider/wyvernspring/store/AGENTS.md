# org/dragonrider/wyvernspring/store

Store implementations that talk to Elasticsearch through `WyvernSpringConnection` and `WyvernSpringQueryBuilder`.

## Files
- `RelicVaultWyvernSpring`: feature store extending `AbstractRelicVault`. Existence is a search hit count >= 1; `readAll` does a count search then a second search for all hits. Constructor `(connection, xmlFile)` imports features from XML and flushes the index.
- `PropertyStoreWyvernSpring`: property store extending `AbstractPropertyStore`, same pattern; `(connection, xmlFile)` imports properties from XML.
- `EventRepositoryWyvernSpring`: audit events extending `AbstractEventRepository`. `saveEvent` indexes an `Event`; hit counts and usage history are computed client-side from searched events.
