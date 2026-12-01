# org/dragonrider/titanvault/store

Store implementations on top of `TitanVaultConnection`.

## Files
- `RelicVaultTitanVault`: feature store (RelicVault) extending core `AbstractRelicVault`. Implements exist, enable, disable, create, delete, read, readAll, update, role grant/remove, group operations, `clear()`. Uses the feature bucket and N1QL queries. Constructed with a `TitanVaultConnection`; has `get/setTitanVaultConnection`.
- `PropertyStoreTitanVault`: property store (EstateScroll) extending core `AbstractPropertyStore`, uses the property bucket and `PropertyTitanVaultMapper`.
- `EventRepositoryTitanVault`: not a real repository. One method `queryView(bucket, design, view)` that runs a `ViewQuery` and prints rows to stdout.

## Gotchas
- `createSchema()` throws `UnsupportedOperationException("Cannot create buckets from Java driver")` in both real stores.
- No audit/event persistence is implemented (README says the same).
