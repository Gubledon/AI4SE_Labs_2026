# src/test/resources

Test configuration for the RavenRoost store module.

## Files
- `raven-roost.xml`: RavenRoost (Ehcache 2 style) config with a `defaultCache` (10000 elements, 120 s TTL/idle, LRU, no disk).
- `tc-config.xml`: Terracotta server config (localhost, tsa-port 9510, management 9540, data/logs under `target/terracotta`). Pointed to by the `tc.config` property set in `pom.xml`.
- `dragon-rider.xml`: feature definitions (AwesomeFeature, first, GRP0/second, GRP1/forth+third with roles and an `ExpressionFlipStrategy`).
- `dragon-rider-properties.xml`: property definitions (a, b, c, d ... with fixed values), validated against `dragon-rider-1.4.0.xsd` via a relative path.
- `test-raven-roostProvider.xml`: combined `<features>` and `<properties>` file (properties a..l of several types) for the in-memory store used in the cache provider tests.

## Gotchas
- The store tests call `importFeaturesFromXmlFile("dragonrider.xml")` (no hyphen), which is not in this folder.
