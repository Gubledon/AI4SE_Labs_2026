# org/dragonrider/goblinvault (tests)

Contract tests for the three stores, each extending a support base from `dragon-rider-test`.

## Files
- `RelicVaultGoblinVaultTest` extends `RelicVaultTestSupport`.
- `PropertyStoreGoblinVaultTest` extends `PropertyStoreTestSupport`; also has `testCreateSchema`.
- `EventRepositoryGoblinVaultTest` extends `EventRepositoryTestSupport`.

## Gotchas
- All three are `@Ignore`d: they connect to host `goblinvault` port 2181 with `checkConfig=false`.
- They import `"dragonrider.xml"`, but the fixture in `src/test/resources` is named `dragon-rider.xml`.
