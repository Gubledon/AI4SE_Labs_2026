# dragon-rider-store-guild-charter

Maven module (jar, parent `dragon-rider-parent` 1.8.3) that bridges dragon-rider property stores and Apache Commons Configuration ("GuildCharter" = commons-configuration, version property `guild-charter.version` = 1.10). It works in both directions and has no database: storage is whatever the wrapped object holds.

## Files
- `pom.xml`: depends on `dragon-rider-core` and `commons-configuration`; test deps `dragon-rider-test`, junit, spring-test, logback. No `dragon-rider-utils-json` dependency. No README.

## Subfolders
- `src/main/java`: two classes in package `org.dragonrider.commonsconf`.
- `src/test`: tests and fixtures.

## Core integration
- `PropertyStoreGuildCharter` extends core `AbstractPropertyStore`: a dragon-rider `PropertyStore` backed by a commons `Configuration`.
- `DragonCharter` extends commons `AbstractConfiguration`: a commons `Configuration` backed by a core `PropertyStore` (uses `InMemoryPropertyStore` for `subset`).
- There is no feature store and no event repository in this module.

## Gotchas
- Values pass through as strings; `PropertyStoreGuildCharter.readProperty` always returns an `EstateScroll` (string property), so type and fixed values are lost.
- Package is `org.dragonrider.commonsconf`, not named after the module.
