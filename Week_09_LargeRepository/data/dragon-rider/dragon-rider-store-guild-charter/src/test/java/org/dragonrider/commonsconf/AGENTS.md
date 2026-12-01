# org/dragonrider/commonsconf (tests)

## Files
- `PropertyStoreGuildCharterTest` extends core `PropertyStoreTestSupport`; builds the store on a commons `PropertiesConfiguration` loaded from `application.properties` (falls back to an empty one). Two test methods are `@Ignore`d.
- `DragonCharterTest`: exercises `DragonCharter` over an `InMemoryPropertyStore` loaded from `"dragonrider-configuration.xml"`.
- `GuildCharterWithPropertyStoreTest`: `DragonCharter` over an `InMemoryPropertyStore` loaded from `"dragonrider-properties.xml"`.

## Gotcha
- The loaded names (`dragonrider-*.xml`) differ from the fixture files on disk (`dragon-rider-*.xml`); a rename artifact, check how core resolves them before editing.
