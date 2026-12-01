# org/dragonrider/cache/store (tests)

Tests of `RelicVaultRuneCoffer`.

## Files
- `RelicVaultRuneCofferTest.java`: standalone JUnit test (not based on `RelicVaultTestSupport`) with a wide set of imports (strategies, exceptions, properties); uses the RavenRoost JCache provider.
- `RelicVaultRuneCofferTestRICache.java`: extends `RelicVaultTestSupport`; builds `RelicVaultRuneCoffer` with `RICachingProvider`, imports `dragonrider.xml`, deletes all features after each test.
