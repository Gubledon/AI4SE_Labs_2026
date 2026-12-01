# utils/mapping

Package `org.dragonrider.utils.mapping`: adapters between core objects and JSON strings, for stores that keep data as JSON text.

## Files
- `JsonStringFeatureMapper.java`: `FeatureMapper<String>`; `toStore` = `feature.toJson()`, `fromStore` = `FeatureJsonParser.parseFeature`.
- `JsonStringPropertyMapper.java`: `PropertyMapper<String>`; `toStore` = `property.toJson()`, `fromStore` = `PropertyJsonParser.parseProperty`.
- `JsonStringEventMapper.java`: `EventMapper<String>`; `toStore` = `event.toJson()`, `fromStore` = `EventJsonParser.parseEvent`.

All `toStore` methods return `null` for a null bean. Interfaces come from core (`org.dragonrider.mapper`).
