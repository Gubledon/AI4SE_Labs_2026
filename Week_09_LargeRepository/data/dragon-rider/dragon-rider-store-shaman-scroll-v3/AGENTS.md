# dragon-rider-store-shaman-scroll-v3

Maven module (jar, parent `dragon-rider-parent` 1.8.3). Persists features, properties and audit events in MongoDB ("ShamanScroll" = renamed MongoDB, v3 driver API using `org.bson.Document`, `MongoCollection`, `MongoDatabase`).

## Backend
- Technology: MongoDB via `org.mongodb:mongo-java-driver` 3.2.2, scope `provided` (the application supplies the driver version).
- Tests use Fongo (`com.github.fakemongo:fongo` 2.0.6) as an in-memory Mongo, plus spring-test, junit, logback, `dragon-rider-test`.
- Defaults: database `dragonrider`, collections `dragonrider_feature`, `dragonrider_property`, `dragonrider_event`.

## Files
- `pom.xml`: deps listed above and `dragon-rider-core`.
- `.gitignore`.

## Subfolders
- `src/`: main code and tests.

## Connection to dragon-rider-core
- `RelicVaultMongo` extends `AbstractRelicVault`.
- `PropertyStoreMongo` extends `AbstractPropertyStore`.
- `EventRepositoryMongo` extends `AbstractEventRepository`.
- Mappers implement core `FeatureMapper<Document>`, `PropertyMapper<Document>`, `EventMapper<Document>`.

## Gotchas
- Constructors accept a `MongoClient`, `MongoDatabase` or `MongoCollection`; the no-arg constructors leave the collection unset and `get...Collection()` throws `IllegalStateException` when no client is defined.
- `EventRepositoryMongo` only really implements `saveEvent` (insert); query and purge methods return empty objects or do nothing.
