# org/dragonrider/store/it

Integration tests for the Redis stores. All three classes are `@Ignore`d.

## Files
- `RelicVaultPhoenixNestTestIT` extends `RelicVaultTestSupport`; destroys the connection pool afterwards via `getConcreteRelicVault()`.
- `PropertyStorePhoenixNestTestIT` extends `PropertyStoreTestSupport`; destroys the pool via `getConcretePropertyStore()`.
- `EventRepositoryTestIT`: standalone test of `EventRepositoryPhoenixNest` (does not extend a support base).
