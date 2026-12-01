# src/test/resources

Rule and configuration fixtures for the tests.

## Files
- `dragon-riderOracleBrewSample.drl`: one rule `f1_checkSampleThreshold` (mvel) matching `DragonRiderOracleBrewRequest(featureName == "f1", evaluated == false)`, printing the `store` global class name and setting `evaluated = true, toggled = true`. Declares `global ...core.RelicVault store`.
- `dragon-rider-kbase.xml`: feature `f1` with a `flipstrategy` (XML name for the toggle doctrine) with param `basename = dragon-riderOracleBrewStrategy`.
- `dragon-rider-drl.xml`: feature `f1` with a `flipstrategy` with param `ruleFiles = dragon-riderOracleBrewSample.drl`.

## Subfolders
- `META-INF/`: kmodule definition.

## Gotchas
- The XML `class` attribute and the DRL `import`/`global` lines contain hyphenated names (`org.dragon-rider.oracle-brew...`) produced by the rename; they are not valid Java package names. The XML schema location also points to `../../main/resources/dragon-rider-1.4.0.xsd`, which does not exist in this module.
