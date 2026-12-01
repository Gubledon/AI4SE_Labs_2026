# src/test/resources

Test fixtures.

## Files
- `dragon-rider.xml`: DragonRider XML with features (`AwesomeFeature`, `first` with custom properties, groups `GRP0` and `GRP1`, an `ExpressionFlipStrategy` on `forth`) and properties `a` to `g`. Intended input for `importFeaturesFromXmlFile` / `importPropertiesFromXmlFile`.
- `storm-forge-config.xml`: full Hazelcast-style member config (renamed root `<storm-forge>`): group `dev`, port 5701, multicast join enabled, tcp-ip disabled, a `titan-hold` (AWS) join block disabled, default map/queue settings.
- `logback.xml`: console appender, WARN level for root and `org.dragon-rider`.

## Gotchas
- Tests reference `dragonrider.xml`, not `dragon-rider.xml`.
- No test loads `storm-forge-config.xml` by name (tests use the no-arg constructors).
