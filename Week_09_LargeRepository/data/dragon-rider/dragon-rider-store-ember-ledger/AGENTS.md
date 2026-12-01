# dragon-rider-store-ember-ledger

Maven module (jar, parent `dragon-rider-parent` 1.8.3) that bridges dragon-rider properties with Netflix Archaius ("EmberLedger" is the renamed Archaius, `com.netflix.archaius:archaius-core` 0.7.3). It works in both directions: a property store backed by an Archaius/commons-configuration configuration, and a polled Archaius source fed by a dragon-rider `PropertyStore`. Properties only; no feature or event store.

## Important files
- `pom.xml`: depends on `dragon-rider-store-guild-charter` (commons-configuration bridge), `archaius-core`, spring-core and spring-context. Test deps: junit, `dragon-rider-test`, spring-test, logback.

## Subfolders
- `src/main/java/org/dragonrider/emberledger`: the two classes.
- `src/test`: tests and XML/properties test data.

## How it connects to core
- `PropertyStoreEmberLedger` extends `PropertyStoreGuildCharter` (from the guild-charter module); `DragonRiderPolledConfigurationSource` implements Archaius `PolledConfigurationSource` and reads any core `PropertyStore`.

## Gotchas
- Archaius `ConfigurationManager` is a global singleton; `PropertyStoreEmberLedger` installs its configuration only if none is installed yet.
- Property values cross to Archaius as strings, so `fixedValues` constraints are not enforced.
