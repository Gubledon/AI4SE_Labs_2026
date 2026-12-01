# org/dragonrider/titanvault/test

Integration tests that run the shared core test suites against a live TitanVault server.

## Files
- `RelicVaultTitanVaultTest`: extends `RelicVaultTestSupport` (from `dragon-rider-test`). Connects to 127.0.0.1 as Administrator/password, bucket `dragonriderFeatures`, calls `clear()` then `importFeaturesFromXmlFile("dragonrider.xml")`.
- `PropertyStoreTitanVaultTest`: extends `PropertyStoreTestSupport`, bucket `dragonriderProperties`, imports `test-dragonrider-features.xml`.

## Gotchas
- Both classes are `@Ignore`d; running them needs a server with the buckets and indexes from the README.
- The imported XML names (`dragonrider.xml`, `test-dragonrider-features.xml`) differ from this module's own `src/test/resources/dragon-rider.xml`.
