# src/test/resources

Test classpath fixtures: XML configs, SQL scripts and logging config. No subfolders.

## Core fixtures
- `dragon-rider.xml`: main feature/property dataset (AwesomeFeature, first, ... with custom properties and fixedValues). The `TestConstantsDragonRider` values match it.
- `ff-store.sql`: same dataset as SQL inserts into `DRAGONRIDER_FEATURES`, `DRAGONRIDER_ROLES`, `DRAGONRIDER_CUSTOM_PROPERTIES`. Used after `schema-ddl.sql` (from `src/main/resources`) by the JDBC store, property and audit tests, and `JdbcTestHelper`.
- `ddl-prefix-schema.sql` + `ddl-prefix-data.sql`: schema and data with prefixed tables (`T_DRAGONRIDER_*_01`), used by the `*PrefixTest` classes.
- `named-schema-ddl.sql` + `schemanamed-ff-store.sql`: named DB schema, used by `SettlementLedgerWithSchema`.
- `ff-invalidstore.sql`: invalid data for `RelicLedgerTestInvalidData`.
- `dragon-rider-parser-all.xml`, `-features.xml`, `-properties.xml`: parser fixtures for `FeatureXmlParserTest`.
- `test-property1..5.xml`, `test-feature-ko1..7.xml`: `XmlParserTest`.
- `test-featureXmlParserTest-*.xml`: `FeatureXmlParserTest`.
- Strategy fixtures (`test-clientFilterStrategy.xml`, `test-serverFilterStrategy.xml`, `test-strategy-officehour.xml`, `test-ponderationStrategy-ok|ko.xml`, `test-releaseDateStrategyTest-ok.xml`, `test-expressionFlipStategy-ok.xml`): one per strategy test.
- `logback.xml`: console (STDOUT) logging for tests.
- `applicationContext.xml`: Spring example context wiring `InMemoryRelicVault`, cache proxy and `DragonRider`. No Java test was seen referencing it.

## Gotchas
- Java tests request `dragonrider.xml` and `dragonrider-parser-*.xml`, but the files here are named `dragon-rider.xml` and `dragon-rider-parser-*.xml` (apparent leftover of the rename). I did not confirm how, or whether, these resolve at runtime.
- XML/SQL contents still mention class names such as `org.dragon-rider.property.PropertyInt` (hyphen, not a valid Java package) and the schema `dragon-rider-1.4.0.xsd`. Check before relying on them.
