# org.dragonrider.emberledger

## Important files
- `PropertyStoreEmberLedger`: extends `PropertyStoreGuildCharter`. Constructor `(AbstractConfiguration)` registers the configuration and calls `ConfigurationManager.install(dc)` if Archaius has none installed. Constructor `(PropertyStore source)` wraps the source in a `DragonCharter` (commons-configuration adapter) first.
- `DragonRiderPolledConfigurationSource`: implements Archaius `PolledConfigurationSource`. `poll()` reads `readAllProperties()` from the wrapped `PropertyStore`, converts each value with `asString()` and returns `PollResult.createFull(map)`. Throws `IllegalStateException` if no store is set. Use with `DynamicConfiguration` and a polling scheduler.

## Gotchas
- Javadoc mentions "InMemoru"/polling in memory; the source works with any `PropertyStore`.
