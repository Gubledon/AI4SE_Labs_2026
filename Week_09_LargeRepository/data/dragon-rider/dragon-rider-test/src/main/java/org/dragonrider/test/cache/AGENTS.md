# test/cache

Test support for cache managers.

## Files
- `AbstractCacheManagerJUnitTest.java`: abstract JUnit base for `DRAGONRIDERCacheManager` implementations. Subclass supplies `getCacheManager()`; `@Before initialize()` fetches it, `@After clean()` calls `clearFeatures()` and `clearProperties()`. Tests put/evict/clear features (`testPutOK`, `testPutSeveral`, `testEvictOK`, `testPutAvoidDoublon`, `testClear`, ...).
- `package-info.java`: package docs.

Example subclass: `InMemoryFeatureCache` in `src/test`.
