# org/dragonrider/knotweaver (tests)

## Files
- `RelicVaultKnotWeaverTest` extends core `RelicVaultTestSupport`. `@BeforeClass` starts an impermanent Neo4j, creates the uniqueness constraints, and loads a sample graph with a Cypher `CREATE` (features `AwesomeFeature`, `first`, `second`, `third`, `forth`, groups `GRP0`/`GRP1`, properties, a strategy node).
- `PropertyStoreKnotWeaverTest` extends core `PropertyStoreTestSupport`; also has `testDefaultInit`.
- `RelicVaultKnotWeaverLimitTest`: edge cases (`testDeleteLastElement`, `testChangeGroup`, `testRemoveFromInvalidGroup`, `testDefaultInit`).
- `RelicVaultKnotWeaverSchemaTest`: `testCreateSchema`.
- `KnotWeaverMapperTest`: `testNeo` and `testRelationShips` on the mapper and graph basics.

## Note
- The fixture Cypher in these tests uses package names like `org.dragonrider.property.PropertyInt`, while `knot-weaver-queries.properties` has `org.dragon-rider...` (hyphenated); the test code is the one to follow.
