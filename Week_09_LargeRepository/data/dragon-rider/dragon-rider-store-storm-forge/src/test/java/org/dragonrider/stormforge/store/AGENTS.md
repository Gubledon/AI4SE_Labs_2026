# store (tests)

Contract tests that reuse the shared suites from `dragon-rider-test`.

## Files
- `RelicVaultStormForgeTest`: extends `RelicVaultTestSupport`; builds a `RelicVaultStormForge` and calls `importFeaturesFromXmlFile("dragonrider.xml")`.
- `PropertyStoreStormForgeTest`: extends `PropertyStoreTestSupport`; builds a `PropertyStoreStormForge` and calls `importPropertiesFromXmlFile("dragonrider.xml")`.

## Gotchas
- Both import `dragonrider.xml`, but the file in `src/test/resources` is `dragon-rider.xml`. Likely a rename mismatch.
- Both start a real Hazelcast member (multicast join in the test config).
