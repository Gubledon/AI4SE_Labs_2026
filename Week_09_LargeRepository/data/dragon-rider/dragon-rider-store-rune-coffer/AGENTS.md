# dragon-rider-store-rune-coffer

Maven module (jar, parent `dragon-rider-parent` 1.8.3). Generic feature store and property store on top of any JSR-107 (`javax.cache`) provider, called "RuneCoffer" here.

## Backend
- Technology: JSR-107 JCache API (`javax.cache:cache-api` 1.1.1, compile scope). The concrete provider is chosen at runtime by class name.
- Test-scope providers in the pom: JSR107 reference implementation (`cache-ri-impl`), Ehcache 3.8.1, Hazelcast 3.12.4. Compiler set to Java 1.8.
- Data is held in caches (store-by-value); there is no separate database.

## Files
- `pom.xml`: deps and versions above, plus `dragon-rider-core`, `jansi`, and test deps (`dragon-rider-test`, junit, logback). Properties `raven-roost.version`, `ember-forge.version`, `storm-forge.version` are declared but not used in this pom.
- `.gitignore`.

## Subfolders
- `src/`: main code and tests.

## Connection to dragon-rider-core
- `RelicVaultRuneCoffer` extends `AbstractRelicVault`.
- `PropertyStoreRuneCoffer` extends `AbstractPropertyStore`.
- `DragonRiderRuneCofferManager` implements `DRAGONRIDERCacheManager`.
- No event repository in this module.

## Gotchas
- `RavenRoostCachingProvider` (`org.ravenroost.jsr107`) is imported by some tests but no RavenRoost dependency is declared in this pom.
