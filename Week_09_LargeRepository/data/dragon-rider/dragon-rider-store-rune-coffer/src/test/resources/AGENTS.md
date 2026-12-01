# src/test/resources

Test configuration for the JSR-107 store module.

## Files
- `dragon-rider.xml`: sample feature/property definitions for tests.
- `raven-roost.xml`: RavenRoost config with a `defaultCache` (10000 elements, 120 s TTL/idle, LRU) and a `BigMemory` cache (512M heap, 32G off-heap, eternal).
- `test-raven-roostProvider.xml`: `<dragon-rider>` file with `<features>` (AwesomeFeature, first, GRP0, GRP1 ...) and properties for the in-memory store.
