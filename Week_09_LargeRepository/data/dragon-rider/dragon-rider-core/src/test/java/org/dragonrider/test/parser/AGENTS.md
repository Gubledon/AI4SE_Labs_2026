# test/parser

Tests for XML configuration parsing. All plain JUnit, no base class.

## Files
- `XmlParserTest`: parses `test-property1..5.xml` (properties) and `test-feature-ko1..7.xml` (invalid features).
- `FeatureXmlParserTest`: uses `test-featureXmlParserTest-*.xml` (ok, ko-uidrequired, ko-enablerequired, import-export), `dragonrider-parser-all/features/properties.xml`, `dragonrider.xml`.
- `ParameterUtilsTest`: parameter parsing helpers.

## Gotchas
- Tests ask for `dragonrider-parser-*.xml`; the files in `src/test/resources` are `dragon-rider-parser-*.xml`.
