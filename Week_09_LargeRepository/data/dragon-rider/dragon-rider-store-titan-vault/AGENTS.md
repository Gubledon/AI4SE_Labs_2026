# dragon-rider-store-titan-vault

Maven module (jar, parent `dragon-rider-parent` 1.8.3) with a persistence backend for dragon-rider on "TitanVault". The pom pulls `com.couchbase.client:java-client` 2.5.2, so the real database is a Couchbase-style document store queried with N1QL and views. It stores features and properties as JSON documents in buckets.

## Files
- `pom.xml`: depends on `dragon-rider-core`, `dragon-rider-utils-json`, the Couchbase java-client, slf4j/logback; test deps `dragon-rider-test` and junit. Java 1.8.
- `README.md`: usage. Says only feature and property stores exist (event repository "not yet implemented"), buckets must be flushable, primary GSI indexes must be created by hand. Its example uses bucket names `dragon-riderFeatures`/`dragon-riderProperties` and version 1.6.6-SNAPSHOT, which do not match the constants or the pom.

## Subfolders
- `src/`: all sources and tests.

## Core integration
- `RelicVaultTitanVault` extends `AbstractRelicVault` (feature store).
- `PropertyStoreTitanVault` extends `AbstractPropertyStore` (property store).
- Mappers implement core `FeatureMapper<JsonDocument>` and `PropertyMapper<JsonDocument>`.

## Gotchas
- `createSchema()` throws `UnsupportedOperationException` in both stores: buckets and indexes are created outside Java.
- `EventRepositoryTitanVault` is not an `EventRepository`; it is a stub that prints view rows with `System.out`.
- Tests are `@Ignore`d because they need a live server on 127.0.0.1.
