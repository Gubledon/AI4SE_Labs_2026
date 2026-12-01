# store

The public stores of the storm-forge backend. Both are thin subclasses of rune-coffer stores and only choose a `CacheManagerStormForge`.

## Files
- `RelicVaultStormForge`: extends `RelicVaultRuneCoffer` (feature store). Public constructors: no-arg, `(String xmlConfigFileName, Properties)`, `(Config, Properties)`. The `(CacheManagerStormForge)` constructor is private.
- `PropertyStoreStormForge`: extends `PropertyStoreRuneCoffer` (property store). Same constructors, but the `(CacheManagerStormForge)` constructor is public.

## Gotchas
- Javadoc on `PropertyStoreStormForge` says "Implementation of RelicVault", which is wrong; it is a property store.
- Each store creates its own cache manager, hence its own Hazelcast instance, unless one is passed in (only possible for the property store).
