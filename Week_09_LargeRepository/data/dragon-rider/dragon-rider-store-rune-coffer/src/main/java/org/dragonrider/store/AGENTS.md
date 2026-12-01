# org/dragonrider/store

Feature and property stores that persist into a JSR-107 cache through `DragonRiderRuneCofferManager`.

## Files
- `RelicVaultRuneCoffer.java`: feature store, extends core `AbstractRelicVault`. Constructors take a `DragonRiderRuneCofferManager` or a caching provider class name. Uses `getFeature`/`putFeature` on the manager; throws `FeatureNotFoundException`, `FeatureAlreadyExistException`, `GroupNotFoundException`. Same operations as the other relic vaults (CRUD, enable/disable, roles, groups).
- `PropertyStoreRuneCoffer.java`: property store, extends `AbstractPropertyStore`. Same two constructors; throws `PropertyNotFoundException` / `PropertyAlreadyExistException`.
- `package-info.java`: package javadoc ("Leverage on JSR107 to implement Store").

## Gotchas
- Durability depends entirely on the chosen JCache provider; the store itself adds no persistence.
