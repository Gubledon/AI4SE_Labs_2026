# property (tests)

## Files
- `PropertyStorePhoenixVaultIT`: extends `PropertyStoreTestSupport`, runs with `LocalstackDockerTestRunner` against `http://localhost:4569`. `@Ignore`d (needs Docker). Creates `PropertyStorePhoenixVault` with a custom client and imports `test-dragonrider-features.xml`, which is not in this module's test resources.
