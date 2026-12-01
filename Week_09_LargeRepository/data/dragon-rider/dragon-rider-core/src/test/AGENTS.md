# src/test

Test sources and fixtures for the `dragon-rider-core` module (JUnit 4, Mockito, Spring `EmbeddedDatabaseBuilder` for HSQL).

## Subfolders
- `java/`: all test code, package root `org.dragonrider`.
- `resources/`: XML/SQL fixtures and `logback.xml` on the test classpath.

## Gotchas
- DB-backed tests use in-memory HSQL. The schema script `schema-ddl.sql` is not in this folder; it comes from `src/main/resources` via the classpath.
- Many tests load fixtures by name (e.g. `dragonrider.xml`, `dragonrider-parser-all.xml`) while the files in `resources/` are named `dragon-rider.xml`, `dragon-rider-parser-*.xml`. See `resources/AGENTS.md` before touching either side.
