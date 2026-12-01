# dragon-rider-test

Shared test-support jar (`org.dragon-rider:dragon-rider-test`, version 1.8.3, parent `dragon-rider-parent`). Provides abstract JUnit base classes, assertion helpers, a dataset XML and logback configs that other modules reuse to test their stores, caches and audit repositories.

## Files
- `pom.xml`: depends on `dragon-rider-core`, `jcl-over-slf4j`, `logback-classic`, `junit` (compile scope, so it is shipped to consumers). `hsqldb`, `mockito-all`, `spring-jdbc` are test scope only.
- `.gitignore`: ignores `/bin`.

## Subfolders
- `src/main/`: the reusable support code and resources (this is the published artifact content).
- `src/test/`: tests that exercise the support classes against the in-memory implementations.

## Notes
- Consumers (for example `dragon-rider-utils-json`) pull this module with `test` scope.
- Not an application: no entry point, no main class.
