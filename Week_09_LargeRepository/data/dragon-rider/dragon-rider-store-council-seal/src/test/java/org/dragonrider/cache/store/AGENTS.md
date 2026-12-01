# org.dragonrider.cache.store (tests)

Embedded-Consul tests for the stores.

## Important files
- `RelicVaultCouncilSealEmbeddedTest`: extends core test base `RelicVaultTestSupport`; starts an embedded Consul (datacenter `test-dc`, HTTP port 8800), builds `RelicVaultCouncilSeal` and imports `dragonrider.xml`. `@Ignore`d.
- `PropertyStoreCouncilSealEmbeddedTest`: same idea for `PropertyStoreCouncilSeal`, extends `PropertyStoreTestSupport`. `@Ignore`d.

## Subfolders
- `it`: integration tests against a real local Consul.

## Gotchas
- The tests import `dragonrider.xml`, but the test resource here is named `dragon-rider.xml`; check this before un-ignoring.
