# org/dragonrider/wyvernspring

Connection, query building and JSON conversion for the Elasticsearch backend.

## Files
- `WyvernSpringConnection`: built with `(WyvernSpringConnectionMode, indexName, URL...)`. Depending on mode it creates a native node client, a `TransportClient`, or a Jest HTTP client (default). `execute(action[, allowFailure])` and `search(..)` run Jest requests and wrap failures in `FeatureAccessException`. Its own javadoc calls the design "Poor design ... to be challenged".
- `WyvernSpringConnectionMode`: enum `NATIVE_HERALDHALLENT`, `TRANSPORT_HERALDHALLENT`, `JEST_HERALDHALLENT`.
- `WyvernSpringQueryBuilder`: builds Jest `Search`/`Index`/`Update`/`Delete`/`Flush` requests for features, properties and events (match queries on `uid`, `group`, etc.), always against the connection's index and the type names below.
- `WyvernSpringConstants`: type names `feature`, `property`, `event`.
- `FeatureConverter`, `PropertyConverter`: Gson serializer/deserializer pairs for `Feature` and `Property`. Serialization reuses `toJson()`; deserialization rebuilds objects (properties through `PropertyFactory.createProperty`). Registered in the Jest client's Gson.

## Subfolders
- `store/`: the three store classes.

## Gotchas
- The constructor deletes any existing index with the given name and creates a new one in native and Jest modes (data loss on connect).
- Constructor catches `IOException` from Jest init and ignores it (comment suggests a dedicated exception), so a failed connection surfaces later as a null client.
- Transport and native modes set only `esClient`; the query path (`execute`) uses the Jest client.
