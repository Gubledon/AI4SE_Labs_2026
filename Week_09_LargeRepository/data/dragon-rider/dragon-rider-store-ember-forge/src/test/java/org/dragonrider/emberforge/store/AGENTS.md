# org.dragonrider.emberforge.store (tests)

## Important files
- `RelicVaultEmberForgeTest`: extends `RelicVaultTestSupport`; starts a grid, builds `RelicVaultEmberForge(grid)` and imports `dragonrider.xml`.
- `PropertyStoreEmberForgeTest`: extends `PropertyStoreTestSupport`, same pattern for `PropertyStoreEmberForge`.

## Gotchas
- Tests import `dragonrider.xml`, while the resource in this module is named `dragon-rider.xml`.
