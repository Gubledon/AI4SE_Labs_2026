# META-INF

## Files
- `kmodule.xml`: the KIE module descriptor read by `newKieClasspathContainer()`. Defines kbase `SampleDRAGONRIDEROracleBrewtrategy` (all packages) with ksession `dragon-riderOracleBrewStrategy`.

The base-name mode of `DragonRiderOracleBrewService` looks up a session by that name; the Java test uses `dragonriderOracleBrewStrategy` (no hyphen), which does not match this file.
