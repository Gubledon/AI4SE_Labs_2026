# dragon-rider-store-storm-forge

Distributed in-memory backend. The "storm-forge" name is a rename of Hazelcast. It is a thin layer over `dragon-rider-store-rune-coffer` (the JCache/JSR-107 based store): it only supplies a Hazelcast-backed cache manager. Maven jar, parent `dragon-rider-parent` 1.8.3.

## Technology
Hazelcast (`com.hazelcast:hazelcast` 3.5.3, property `storm-forge.version`) through JCache (`HazelcastServerCachingProvider`). Java source/target 1.8.

## Files
- `pom.xml`: depends on `dragon-rider-store-rune-coffer` (`${project.version}`), `hazelcast`, `jansi` 1.11; test deps `dragon-rider-test`, junit, logback, jcl-over-slf4j. Also defines `jsr107.version` 1.0.0 (not used in dependencies).

## Subfolders
- `src/main/java`: `CacheManagerStormForge` plus the two stores.
- `src/test`: JUnit tests and Hazelcast/DragonRider XML configs.

## Entry points and core connection
- `store/RelicVaultStormForge` extends `RelicVaultRuneCoffer` (feature store).
- `store/PropertyStoreStormForge` extends `PropertyStoreRuneCoffer` (property store).
- `CacheManagerStormForge` extends `DragonRiderRuneCofferManager` (the cache manager from the rune-coffer module). All real logic is inherited from rune-coffer.

## Gotchas
- `CacheManagerStormForge.initCachingProvider` calls `Hazelcast.newStormForgeInstance(config)`, a renamed method; real Hazelcast has `newHazelcastInstance`. Check it compiles against the renamed artifact before relying on it.
- Constructors with `Properties` call `System.setProperties(...)`, replacing JVM system properties globally.
- Tests load `dragonrider.xml` but the test resource is named `dragon-rider.xml`. Rename side effect.
