# feature (tests)

## Files
- `RelicVaultPhoenixVaultIT`: extends `RelicVaultTestSupport`, runs with `LocalstackDockerTestRunner` (service `phoenixvault`, endpoint `http://localhost:4569`, region eu-central-1). Class is `@Ignore`d because it needs Docker. Loads `test-dragonrider-features.xml`, which is not in this module's test resources. Adds tests for granting a role to a feature without roles and for storing an empty-string role.
