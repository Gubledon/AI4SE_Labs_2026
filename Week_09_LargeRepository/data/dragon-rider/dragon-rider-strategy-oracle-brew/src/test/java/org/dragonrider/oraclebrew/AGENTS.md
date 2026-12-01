# oraclebrew (tests)

Each test creates a `DragonRider` with feature `f1` and asserts `exist("f1")` and `check("f1")` are true (the sample rule always toggles `f1` on).

## Files
- `DragonRiderOracleBrewKBaseProgrammatic.java`: sets `new DragonRiderOracleBrewToggleDoctrine("dragonriderOracleBrewStrategy")` on a feature in code.
- `DragonRiderOracleBrewKBaseXml.java`: loads `dragonrider-kbase.xml`.
- `DragonRiderOracleBrewDRLFilesProgrammatic.java`: uses `Util.set("dragonriderOracleBrewSample.drl")`.
- `DragonRiderOracleBrewDRLFilesXml.java`: loads `dragonrider-drl.xml`.

## Gotchas
- None of the class names end in `Test`, so default Surefire includes will not run them unless the parent pom configures otherwise (not verified).
- The service is a singleton: the four tests conflict if run in one JVM (second init throws), so they need separate forks.
- Referenced names (`dragonrider-kbase.xml`, `dragonriderOracleBrewSample.drl`, ksession `dragonriderOracleBrewStrategy`) differ from the hyphenated files and ksession name in `src/test/resources` (`dragon-rider-kbase.xml`, `dragon-riderOracleBrewSample.drl`, `dragon-riderOracleBrewStrategy`). Rename artefact; they will not resolve as written.
