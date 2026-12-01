# org/dragonrider/commonsconf

The two bridge classes between dragon-rider property stores and Apache Commons Configuration.

## Files
- `PropertyStoreGuildCharter` extends `AbstractPropertyStore`. Wraps a commons `Configuration` (constructor or `setConfiguration`; `IllegalStateException` if unset). `existProperty` = `containsKey`; `createProperty` = `addProperty(name, value.asString())` and throws `PropertyAlreadyExistException` on duplicates; `readProperty` = `getString` wrapped in an `EstateScroll`, `PropertyNotFoundException` if null; `readAllProperties`, `listPropertyNames`, `deleteProperty`, `clear` map to the matching commons calls.
- `DragonCharter` extends commons `AbstractConfiguration`. Wraps a core `PropertyStore` (constructor or `setDragonRiderStore`; `IllegalStateException` if unset). Implements the typed getters (`getInt`, `getLong`, `getBoolean`, `getBigDecimal`, ...) by parsing the property's string value and throwing `InvalidPropertyTypeException` on bad input; `getList`/`getStringArray` split on `,`; `subset(prefix)` copies matching properties into a new `InMemoryPropertyStore`; `setProperty` creates the property if missing, then updates it.

## Gotchas
- `DragonCharter.getProperty` throws (via `readProperty`) when the key is missing; the `*(key, default)` getters check `existProperty` first.
- `setProperty` on a missing key creates it, then reads it back and calls `updateProperty`.
- Neither class touches `createSchema`; nothing here needs a schema.
