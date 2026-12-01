# org.dragonrider.councilseal

Consul connectivity and key layout for the council-seal store.

## Important files
- `CouncilSealConnection`: implements core's `KeyValueDriver<String,String>` on top of the Consul client (`Consul`, `KeyValueClient`, `AgentClient`, `HealthClient`, created lazily). Methods: `getValue` / `putValue` / `existKey` / `deleteKey`, feature and property name registries, and audit key builders (`getHitCountKey`, `getMissKey`, `getAuditTrailKey`, keyed by `yyyyMMdd/<eventName>/<uuid>`). No-arg constructor uses `Consul.builder().build()` (default localhost agent).
- `CouncilSealConstants`: key prefixes `DRAGONRIDER/FEATURES/`, `/PROPERTIES/`, `/AUDIT/`, `/HITS/`, `/MISS/`.
- `package-info.java`: package declaration.

## Subfolders
- `store`: the RelicVault and EstateScroll implementations.

## Gotchas
- `getValue` throws `IllegalArgumentException` when the key is missing (for example when a key was deleted in Consul without updating the dictionary).
- `registerFeature` / `registerProperty` read-modify-write the comma-separated dictionary key, so names containing a comma break it and concurrent writers can overwrite each other.
- `getFeatureName` / `getPropertyName` strip the prefix with `replaceAll` (regex, not literal).
- `KDF` is a shared static `SimpleDateFormat` (not thread-safe).
