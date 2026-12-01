# org.dragonrider.emberforge

Entry point that adapts an EmberForge (Ignite) node to the rune-coffer cache manager.

## Important files
- `DragonRiderCacheManagerEmberForge`: extends core-side `DragonRiderRuneCofferManager`. Constructors: no-arg (`Ignition.start()`), XML config file name, `EmberForgeConfiguration`, or an existing `EmberForge` instance. `initCachingProvider` installs an `EmberForgeCachingProviderImpl` around the grid and throws `IllegalStateException` if no grid is set.

## Subfolders
- `runecoffer`: JSR-107 `CachingProvider` / `CacheManager` implementations (the grid does not ship them).
- `store`: `RelicVaultEmberForge` and `PropertyStoreEmberForge`.
