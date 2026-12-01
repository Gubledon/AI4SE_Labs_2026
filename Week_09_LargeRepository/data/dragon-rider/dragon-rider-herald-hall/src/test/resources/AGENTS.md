# src/test/resources

Fixtures for running the shell. The exec plugin also puts this folder on the classpath.

## Files
- `dragon-rider-herald-hall-config.xml`: Spring config. Defines map bean `AUTHORIZED_USERS` (admin/admin, clu/clu) and two `DragonRider` environments: `dev` (loads the features file, audit on) and `int` (uses an `InMemoryRelicVault` bean `INT.STORE` loaded from the same features file).
- `dragon-rider-herald-hall-features.xml`: features `AwesomeFeature`, `first` (role USER, custom properties of several types, fixed values), groups `GRP0` (`second`) and `GRP1` (`forth` with an expression flip strategy `third | second`, and `third`), plus standalone properties `a` to `g`.
- `main.cmd`: Windows batch launcher that checks `JAVA_HOME` and `DRAGONRIDER_HOME`, builds a classpath from `lib/*.jar` (rune-ward, core, herald-hall, store-rune-coffer, jansi, Spring 4.2.3) and runs `MainHeraldHall`.

## Gotchas
- The file names have hyphens in `dragon-rider-herald-hall-*`, while the Java code and the config reference `dragonrider-heraldhall-config.xml`. Class names and packages in the XML are hyphenated too (`org.dragon-rider...`), not valid Java names. These look like leftovers of the rename. I did not verify what works at runtime.
- `main.cmd` mentions versions 1.4 and `commons-herald-hall-1.3.1.jar`, not the 1.8.3 of the pom.
