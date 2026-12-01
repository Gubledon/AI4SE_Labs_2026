# oraclebrew

Package `org.dragonrider.oraclebrew`: the rule-engine toggle strategy.

## Files
- `DragonRiderOracleBrewToggleDoctrine.java`: extends core `RevolvingDoctrine`. Constructors: no-arg (for XML/DI), `(String baseName)` and `(Set<String> ruleFiles)`; each initialises the service if not yet initialised. `init(featureName, initParam)` reads init params `basename` or `ruleFiles` (comma separated) from XML and throws `IllegalArgumentException` if neither is present. `evaluate(uid, store, ctx)` wraps the call in a `DragonRiderOracleBrewRequest` and delegates to the service.
- `DragonRiderOracleBrewService.java`: serializable singleton holding the `KieSession`. `initFromBaseName(name)` uses `newKieClasspathContainer()` and `META-INF/kmodule.xml`; `initFromRulesFiles(files)` builds from DRL content via `KieHelper` with `EventProcessingOption.STREAM` and a pseudo clock. `evaluate(request)` sets global `store` (the `RelicVault`), inserts the request, `fireAllRules()`, deletes the fact, returns `toggled`. `getInstance()` throws `IllegalStateException` before init.
- `DragonRiderOracleBrewRequest.java`: fact bean with `featureName`, `relicvault`, `executionContext` (`ToggleContext`), `toggled`, `evaluated`. Rules match on `evaluated == false` to avoid loops.
- `package-info.java`: package docs.

## Gotchas
- `loadResourceAsString` uses `ClassLoader.getSystemResourceAsStream`, so DRL files must be on the system classpath; a missing file causes an NPE rather than a clear error.
- The service logger is created for `DragonRiderOracleBrewToggleDoctrine.class`.
