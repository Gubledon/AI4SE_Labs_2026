# dragon-rider-utils-json

Jackson-based JSON utilities (`org.dragon-rider:dragon-rider-utils-json`, 1.8.3, parent `dragon-rider-parent`). Parses JSON strings back into core objects (`Feature`, `Property`, `Event`) and provides store mappers that serialise those objects to/from JSON strings.

## Files
- `pom.xml`: depends on `dragon-rider-core` and `jackson-databind`; test scope on `dragon-rider-test` (hamcrest-core excluded) and `junit`. Sets `phoenix-nest-forked=true` and a `license.licenseResolver` property.

## Subfolders
- `src/main/java/`: parsers (`org.dragonrider.utils.json`) and mappers (`org.dragonrider.utils.mapping`).
- `src/test/`: parser and mapper-config tests plus an XML dataset.

## Connections
- Serialisation direction uses the core objects' own `toJson()`; this module only does the parsing side and wraps it in `EventMapper`/`FeatureMapper`/`PropertyMapper` implementations from core (`org.dragonrider.mapper`). Stores that persist JSON strings use those mappers.
- No main class or entry point; it is a library.
