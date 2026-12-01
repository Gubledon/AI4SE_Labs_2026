# dragon-rider-strategy-oracle-brew

Optional `ToggleDoctrine` (feature-toggle strategy) module (`org.dragon-rider:dragon-rider-strategy-oracle-brew`, 1.8.3, parent `dragon-rider-parent`). It delegates the decision "is this feature toggled on" to a rule engine (renamed Drools/KIE, "OracleBrew") whose rules are loaded from a kmodule base name or from DRL files.

## Files
- `pom.xml`: depends on `dragon-rider-core`, `drools-core` and `drools-compiler` (property `oracle-brew.version` = 6.3.0.Final), `junit` test scope. Overrides `maven-compiler-plugin` to source/target 1.8.

## Subfolders
- `src/main/java/`: the strategy, the singleton engine service and the fact bean.
- `src/test/`: integration-style tests plus rule/config resources.

## Flow
`DragonRiderOracleBrewToggleDoctrine.evaluate` -> `DragonRiderOracleBrewService.evaluate` -> inserts a `DragonRiderOracleBrewRequest` fact, fires all rules, returns the request's `toggled` flag (default false). Rules must set `evaluated = true` and `toggled = true` via `modify`.

## Gotchas
- The engine session is a JVM-wide singleton initialised once; a second init throws `IllegalStateException`. Tests in the same JVM share it.
- Test resource names and class strings contain hyphens from the rename (`org.dragon-rider...`) that are not valid Java names; see `src/test/resources/AGENTS.md`.
