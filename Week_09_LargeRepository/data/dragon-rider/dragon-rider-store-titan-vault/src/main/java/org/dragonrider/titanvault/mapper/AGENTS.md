# org/dragonrider/titanvault/mapper

Converts between dragon-rider domain objects and Couchbase `JsonDocument`.

## Files
- `FeatureTitanVaultMapper`: implements core `FeatureMapper<JsonDocument>`. `fromStore` parses `jsonDoc.content()` with `FeatureJsonParser` (from `dragon-rider-utils-json`). `toStore` turns `feature.toJson()` into a `JsonObject` via `JsonTranscoder` and adds a `_class` field set to `Feature`'s canonical name. Parse errors become `FeatureAccessException`.
- `PropertyTitanVaultMapper`: implements core `PropertyMapper<JsonDocument>`, same approach using `PropertyJsonParser`.

Both return null for null input.
