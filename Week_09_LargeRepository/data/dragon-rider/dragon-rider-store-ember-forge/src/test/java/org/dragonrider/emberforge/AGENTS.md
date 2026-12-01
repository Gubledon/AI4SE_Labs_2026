# org.dragonrider.emberforge (tests)

## Important files
- `CacheManagerEmberForgeTest`: extends core test base `AbstractCacheManagerJUnitTest`; starts a grid in `@BeforeClass`, builds `DragonRiderCacheManagerEmberForge`, closes the grid afterwards. Its Javadoc says tests are skipped because a grid is required, but the class has no `@Ignore`.

## Subfolders
- `store`: store tests.
