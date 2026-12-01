# dragon-rider-store-knot-weaver

Maven module (jar, parent `dragon-rider-parent` 1.8.3) that stores features, feature groups, toggle strategies and properties as a graph in "KnotWeaver", which is Neo4j renamed: the pom depends on `org.neo4j:neo4j` (version property `version.knot-weaver`, defined in the parent) and the code uses the embedded `GraphDatabaseService` API with Cypher.

## Files
- `pom.xml`: depends on `dragon-rider-core`, `dragon-rider-utils-json`, `neo4j`; test deps include neo4j-io/kernel test-jars, `dragon-rider-test`, spring-test, mockito, hamcrest, junit. Configures `maven-failsafe-plugin` and extra Maven repositories at `m2.knot-weaver.org`. Compiles for Java 1.8.
- `README.md`: Cypher cheat sheet (create sample graph, read, update, delete queries) and pasted Java query constants. It is older than the code: it labels feature-owned properties `DRAGONRIDER_PROPERTY`, whereas the code uses `DRAGONRIDER_FEATURE_PROPERTY` for those.

## Subfolders
- `src/main/java`: package `org.dragonrider.knotweaver` (constants, labels, relationships) with `mapper` and `store` subpackages.
- `src/test`: tests running on an in-memory Neo4j test database, plus resources.

## Core integration
- `RelicVaultKnotWeaver` extends `AbstractRelicVault` (feature store, with groups).
- `PropertyStoreKnotWeaver` extends `AbstractPropertyStore`.
- There is no event repository (audit) in this module.
- Both stores take a `GraphDatabaseService` via constructor or setter; the caller owns the database lifecycle.

## Gotchas
- Cypher is mostly built by string concatenation with unescaped values (quotes in names or descriptions would break or inject), though read queries use `{param}` parameters (Neo4j 2.x/3.x syntax).
- Most methods call `graphDb.beginTx()` and `tx.success()` without closing the transaction.
- `PropertyStoreKnotWeaver.createSchema()` is an empty TODO; `RelicVaultKnotWeaver.createSchema()` creates uniqueness constraints on feature `uid` and group `name`.
