# dragon-rider-store-raven-roost

Maven module (jar, parent `dragon-rider-parent` 1.8.3). Stores features and properties in an in-memory/clustered cache ("RavenRoost" = renamed Ehcache 2.x, `net.sf.ravenroost.*`), and also provides a cache-provider for the core cache proxy.

## Backend
- Technology: Ehcache 2.10.6 (`net.sf.ehcache:ehcache`), optionally clustered through Terracotta (toolkit deps are test scope only).
- Not a database: data lives in cache memory. Per the javadoc in `FeatureCacheProviderRavenRoost`, do not use it as cache in front of an external store in a cluster (nodes do not refresh each other).

## Files
- `pom.xml`: deps on `dragon-rider-core`, `dragon-rider-utils-json`, ehcache; test deps `dragon-rider-test`, junit, logback, Terracotta toolkit. Sets `tc.config` system property to `src/test/resources/tc-config.xml` before integration tests; uses maven-failsafe-plugin; Terracotta repositories declared.
- `.gitignore`: ignores `/target`.

## Subfolders
- `src/`: main code and tests.

## Connection to dragon-rider-core
- `RelicVaultRavenRoost` extends `AbstractRelicVault` (feature store).
- `PropertyStoreRavenRoost` extends `AbstractPropertyStore` (property store).
- `EventRepositoryRavenRoost` extends `AbstractEventRepository` (audit), but is a stub.
- `FeatureCacheProviderRavenRoost` implements `DRAGONRIDERCacheManager`.

## Gotchas
- `EventRepositoryRavenRoost` does nothing useful: `saveEvent` returns false, query methods return null.
- The module is listed in the root `pom.xml` modules.
