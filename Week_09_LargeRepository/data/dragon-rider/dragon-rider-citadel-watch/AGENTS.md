# dragon-rider-citadel-watch

Maven module (jar, parent `dragon-rider-parent` 1.8.3) that exposes a DragonRider instance as a Spring JMX MBean, so features (RelicVault entries) can be listed, toggled and given roles from a JMX console. (CITADELWATCH = renamed JMX.)

## Important files
- `pom.xml`: depends on `dragon-rider-core` and `spring-context`. Test scope: junit, `dragon-rider-test`, spring-test, logback, jcl-over-slf4j. Sets `license.licenseResolver` to `../src/license` (parent-level, that folder is not in this module).
- `README.md`: describes the MBean and two Spring XML setups (own `MBeanExporter` or just component-scan).

## Subfolders
- `src/`: all main and test sources.

## Notes
- Only `DRAGONRIDERMBean` is functional. The rest are stubs (see `src/main/java/org/dragonrider/citadelwatch/`).
- The README documents operation names (`getFeatureAuthRoles`, `addAuthRoleToFeature`) and an ObjectName that differ from the code (`getPermissions`, `grantRoleOnFeature`, `org.dragonrider.citadelwatch:type=DRAGONRIDER`). Trust the code.
