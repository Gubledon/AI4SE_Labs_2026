# org.dragonrider.emberledger (tests)

## Important files
- `PropertyStoreEmberLedgerCommonsConfTest`: extends core `PropertyStoreTestSupport`; builds `PropertyStoreEmberLedger(new DragonCharter(inMemoryStore))` (plain commons-config, no dynamic config). Checks that an uninitialized `PropertyStoreGuildCharter` throws `IllegalStateException`. Some inherited tests are overridden with `@Ignore`.
- `PropertyStoreEmberLedgerPolledSourceTest`: extends `PropertyStoreTestSupport`; builds a `DynamicConfiguration` from `DragonRiderPolledConfigurationSource` with a `FixedDelayPollingScheduler` (1000 ms). Checks `poll` without a store throws `IllegalStateException`. `updateKOInvalidValue` is `@Ignore`d because fixed values are not supported through commons-config.
- `PropertyStoreAsEmberLedgerInputTest`: installs a polled source (100 ms) into `ConfigurationManager` and reads properties `e` and `c` through `DynamicPropertyFactory`; only prints values, no assertions.
