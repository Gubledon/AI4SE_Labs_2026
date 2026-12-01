# org/dragonrider/store

Persistence implementations that keep features, properties and events in RavenRoost (Ehcache 2) caches.

## Files
- `RelicVaultRavenRoost.java`: feature store, extends core `AbstractRelicVault`. CRUD, enable/disable, roles, and groups on the features cache obtained from `DragonRiderRavenRoostWrapper`. Throws `FeatureNotFoundException`, `FeatureAlreadyExistException`, `GroupNotFoundException`. Group operations scan all features via `readAll()`. Constructors: default, `Configuration`, or XML resource name.
- `PropertyStoreRavenRoost.java`: property store, extends `AbstractPropertyStore`. Same constructors; throws `PropertyNotFoundException` / `PropertyAlreadyExistException`.
- `EventRepositoryRavenRoost.java`: extends `AbstractEventRepository`. Stub: `saveEvent` returns false, other methods are `// TODO` returning null / nothing.
- `package-info.java`: package javadoc.

## Gotchas
- Feature and property objects are stored as live cache values; `enable()`/`grantRoleOnFeature()` read, mutate and `put` them back.
- `EventRepositoryRavenRoost` is not functional.
