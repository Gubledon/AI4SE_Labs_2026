# org.dragonrider.emberforge.store

Public store classes for the grid.

## Important files
- `RelicVaultEmberForge`: extends `RelicVaultRuneCoffer` (feature store).
- `PropertyStoreEmberForge`: extends `PropertyStoreRuneCoffer` (property store).
- Both have public constructors taking nothing (starts a node), an XML config file name, an `EmberForgeConfiguration`, or an `EmberForge` instance; each wraps the argument in `DragonRiderCacheManagerEmberForge` and passes it to the private super-constructor.

## Gotchas
- Some Javadoc/comments still say "Hazelcast" or "StormForge" (rename leftovers); the grid is EmberForge.
