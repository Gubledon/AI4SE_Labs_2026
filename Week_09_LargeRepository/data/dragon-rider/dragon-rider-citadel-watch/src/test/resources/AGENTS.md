# src/test/resources

Spring and feature XML for the JMX tests.

## Files
- `applicationContext-dragon-rider-citadel-watch-test.xml`: Spring context with an `MBeanExporter` (annotation-based assembler and naming strategy, autodetect on), a `DragonRider` bean loading `test-dragon-rider-citadel-watch.xml` with `autocreate=false`, and a component-scan of the MBean package.
- `test-dragon-rider-citadel-watch.xml`: feature definitions `citadel-watchEnabledFeature` (enabled), `citadel-watchDisabledFeature` (disabled), `citadel-watchFeatureWithAuth` (disabled, roles ROLE_USER and ROLE_ADMIN).

## Gotchas
- Class names and the component-scan package in the XML are hyphenated (`org.dragon-rider...`), which are not valid Java packages. Looks like an artifact of renaming. The Java test refers to differently named files (see the test folder notes).
