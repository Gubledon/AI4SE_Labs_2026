# store

Tests for the HTTP-backed feature store `RelicVaultHttp`.

## Files
- `RelicVaultHttpTest.java`: extends `RelicVaultTestSupport` (from `dragon-rider-test`), so it runs the shared store contract tests against `new RelicVaultHttp("http://localhost:9998/dragonrider")`. In `@BeforeClass` it creates a `RelicVaultHttpTestIT` and calls `setUp()` to start the server. Overrides a few tests (e.g. grant role when role does not exist, store initialised).
- `RelicVaultHttpTestIT.java`: extends `AbstractWebResourceTestIT`; the Jersey server fixture started by the test above.
