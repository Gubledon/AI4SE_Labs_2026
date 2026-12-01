# src/main/resources

Resources shipped in the jar, therefore visible on the classpath of consuming modules.

## Files
- `test-dragon-rider-features.xml`: sample dataset using the `dragon-rider` XML schema (1.4.0 xsd). Defines features such as `AwesomeFeature` and `first` (with `USER` role and custom properties: `ppint`, `ppdouble`, `ppboolean`, `ppstring`, `ppListInt`, ...).
- `logback-test.xml`: console appender, root `ERROR`, `org.dragon-rider` and `org.springframework` at `WARN` (quiet for CI).
- `logback.xml`: console appender, root `WARN`, `org.springframework` `ERROR`, `org.dragon-rider` `WARN`.

## Gotchas
- Because these logback files are on the main classpath, they affect any module depending on this jar.
- Java code asks for `test-dragonrider-features.xml` (no hyphen in "dragonrider"), not the file name here.
