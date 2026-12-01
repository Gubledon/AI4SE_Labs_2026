# dragon-rider-core

Core library of the DragonRider feature-toggle and property-store project (Maven module, `jar`). It has the public API (`DragonRider`), the feature store and property store abstractions, toggle strategies, audit, caching and XML configuration parsing.

## Build facts (from pom.xml)
- Parent: `org.dragon-rider:dragon-rider-parent:1.8.3`.
- No compile-scope dependencies. Everything in `src/main` uses only the JDK (JDBC via `javax.sql.DataSource`, own JSON code in `utils/JsonUtils`). Test-scope only: junit, hsqldb, commons-dbcp, mockito-all, spring-jdbc, jackson-databind.
- `license.licenseResolver` points to `src/license`.
- `.gitignore` ignores `/target`.

## Layout
- `pom.xml`: module build file.
- `src/main/java/org/dragonrider`: all production code (see its AGENTS.md for the package map).
- `src/main/resources`: XSD schemas and SQL DDL scripts.
- `src/license`: license header template for the license plugin.
- `src/test`: tests, handled by a separate AGENTS.md (not described here).

## Connections
Other modules (JDBC/NoSQL/web/Spring etc. in the parent repo) build on the interfaces `RelicVault`, `PropertyStore`, `EventRepository`, `AuthorizationsManager`, `DRAGONRIDERCacheManager` and `KeyValueDriver`. Names in this repo are renamed: `RelicVault` = feature store, `EstateScroll` = string property, `ToggleDoctrine` = flipping strategy, `RelicLedger`/`EstateLedger`/`SettlementLedger` = JDBC feature store / property store / audit repository.
