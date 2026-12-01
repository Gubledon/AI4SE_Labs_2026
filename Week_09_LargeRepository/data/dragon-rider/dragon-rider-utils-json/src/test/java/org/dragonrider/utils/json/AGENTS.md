# utils/json (tests)

## Files
- `FeatureJsonParserTest.java`: loads `new DragonRider("test-dragonrider-parser.xml")`, round-trips every feature through `toJson()` and `FeatureJsonParser.parseFeature`, and tests `parseFeatureArray` against Jackson-marshalled arrays.
- `PropertyJsonParserTest.java`: tests for `PropertyJsonParser`.
- `EventJsonParserTest.java`: tests for `EventJsonParser`.
- `CustomObjectMapperTest.java`: tests for `DragonRiderCustomObjectMapper`.

## Gotcha
The test loads `test-dragonrider-parser.xml`, while the resource file is named `test-dragon-rider-parser.xml` (hyphenated by the rename). Check the actual classpath name before editing.
