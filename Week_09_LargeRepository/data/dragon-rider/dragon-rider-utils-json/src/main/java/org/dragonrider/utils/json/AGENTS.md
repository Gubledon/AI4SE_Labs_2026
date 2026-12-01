# utils/json

Package `org.dragonrider.utils.json`: JSON to core-object parsing with Jackson.

## Files
- `FeatureJsonParser.java`: final-style utility (private constructor, static Jackson `ObjectMapper`). `parseFeature(json)` reads into a `HashMap` and builds a `Feature` (uid, enable, description, group, permissions, `toggledoctrine`, `customProperties`); also `parseFeatureArray`, `parsePermissions`, flip-strategy and custom-property parsing (uses `PropertyFactory`, `MappingUtil`). Throws `IllegalArgumentException` on bad JSON.
- `PropertyJsonParser.java`: `parseProperty(json)` (name/value/type via `PropertyFactory.createProperty`, optional `fixedValues` list, validated against the value) and `parsePropertyArray`. Returns `null` for null/empty input.
- `EventJsonParser.java`: `parseEvent(json)` builds an audit `Event` from a map (`id`, `timestamp`, `hostName`, `source`, `user`, `name`, `type`, `action`, `value`, `duration`); unknown keys go to the event custom keys.
- `DragonRiderCustomObjectMapper.java`: wraps a lenient Jackson `ObjectMapper` (single quotes and unquoted field names allowed, unknown properties and null primitives do not fail, empty beans OK, date format `dd/MM/yyyy`).
- `package-info.java`: package docs.

## Gotchas
- Parsers cast raw map values (`(Long) eMap.get("timestamp")`, `(Boolean) fMap.get("enable")`), so wrong JSON types raise `ClassCastException` or NPE rather than `IllegalArgumentException`.
- The parsers each use their own plain `new ObjectMapper()`, not `DragonRiderCustomObjectMapper`.
- JSON keys are `toggledoctrine` and `customProperties` (renamed `flipstrategy` concept).
