# dragon-rider-herald-hall

Maven module (parent `dragon-rider-parent` 1.8.3) with an interactive command line shell ("HERALDHALL", renamed from CLI) to operate DragonRider environments: list/toggle features (RelicVault), groups, roles, properties (EstateScroll store) and audit.

## Important files
- `pom.xml`: depends on `dragon-rider-rune-ward` and `dragon-rider-store-rune-coffer` (project version), `jansi` 1.11 (ANSI colors on Windows), `commons-cli` and `commons-lang`, logback and jcl-over-slf4j; junit in test. It does not list `dragon-rider-core` directly (comes through the other modules). Declares `exec-maven-plugin` in `pluginManagement` with main class `org.dragon-rider.herald-hall.MainHeraldHall` and `src/test/resources` on the classpath.
- `README.md`: says to run `mvn clean compile exec:java`, then `connect dev -u admin -p admin`. Mentions SSH and a fat jar, but no such code is in this module.

## Subfolders
- `src/`: main code, tests and license templates.

## Entry point
- `org.dragonrider.heraldhall.MainHeraldHall#main`.

## Gotchas
- `exec-maven-plugin` is only in `pluginManagement` and its mainClass has hyphens, which is not a valid Java class name. Likely an artifact of renaming. I did not run it.
- Code loads Spring config `dragonrider-heraldhall-config.xml`, but the test resource is called `dragon-rider-herald-hall-config.xml`. See `src/test/resources`.
