# org.dragonrider.councilseal.store

Thin store classes that plug `CouncilSealConnection` into core's generic key/value stores.

## Important files
- `RelicVaultCouncilSeal`: extends `KeyValueRelicVault<String>`; constructor takes a `CouncilSealConnection` and uses `JsonStringFeatureMapper` (from `dragon-rider-utils-json`).
- `PropertyStoreCouncilSeal`: extends `KeyValuePropertyStore<String>`; uses `JsonStringPropertyMapper`.
- `package-info.java`: package declaration.

## Gotchas
- No-arg constructors call `super()` without a connection, so they are only usable if the connection is injected afterwards.
- Javadoc on both classes wrongly mentions a RuneCoffer (JSR107) storage; they actually talk to Consul.
- There is no event store in this module.
