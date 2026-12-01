# dragon-rider-store-ember-forge

Maven module (jar, parent `dragon-rider-parent` 1.8.3) that stores features and properties in a distributed in-memory data grid. "EmberForge" is the renamed Apache Ignite (`ignite-core` dependency, package `org.apache.emberforge`). It reuses the JSR-107 (javax.cache) store from `dragon-rider-store-rune-coffer`.

## Important files
- `pom.xml`: depends on `dragon-rider-store-rune-coffer`, `org.apache.ignite:ignite-core`, jansi; properties `jsr107.version` 1.0.0, `ember-forge.version` 1.9.0. Test deps: `dragon-rider-test`, junit, logback. Compiles for Java 1.8.

## Subfolders
- `src/main/java/org/dragonrider/emberforge`: cache manager, plus `runecoffer` (JSR-107 provider/manager for the grid) and `store`.
- `src/test`: tests that start a local grid, and `dragon-rider.xml` test data.

## How it connects to core
- `RelicVaultEmberForge` extends `RelicVaultRuneCoffer` and `PropertyStoreEmberForge` extends `PropertyStoreRuneCoffer`; `DragonRiderCacheManagerEmberForge` extends `DragonRiderRuneCofferManager`. All store logic lives in the rune-coffer module; this module only supplies the grid-backed cache manager.

## Gotchas
- Default constructors call `Ignition.start()`, which starts a grid node.
- There is no event store here.
