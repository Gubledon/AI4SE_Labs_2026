# org/dragonrider/terracotta/it

## Files
- `RelicVaultTerracottaTestIT.java`: `@Ignore`d integration test. Builds a RavenRoost `Configuration` with a Terracotta client at `localhost:9510` (128 MB local heap) and runs the `RelicVaultTestSupport` suite against `RelicVaultRavenRoost`. Needs a running Terracotta server (see `tc-config.xml` in test resources). Comment in code says it works but is too slow for every build.
