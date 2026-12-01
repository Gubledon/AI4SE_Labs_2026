# dragon-rider-store-wyvern-spring

Maven module (jar, parent `dragon-rider-parent` 1.8.3): search-engine backend for dragon-rider. The pom uses Elasticsearch 1.7.5 (`org.elasticsearch:elasticsearch`), the Jest HTTP client (`io.searchbox:jest` 6.3.1), httpclient, gson, and `spring-data-elasticsearch` (test scope only). It stores features, properties and audit events as documents in one index. No README in this module.

## Files
- `pom.xml`: dependencies as above plus `dragon-rider-core`; test deps `dragon-rider-test`, junit, logback.

## Subfolders
- `src/`: sources and tests.

## Core integration
- `RelicVaultWyvernSpring` extends `AbstractRelicVault` (feature store).
- `PropertyStoreWyvernSpring` extends `AbstractPropertyStore` (property store).
- `EventRepositoryWyvernSpring` extends `AbstractEventRepository` (audit events).

## Gotchas
- `WyvernSpringConnection`'s constructor deletes and recreates the index (native and Jest modes), so connecting wipes existing data.
- All tests are `@Ignore`d.
