# org/dragonrider/wyvernspring/store

## Files
- `RelicVaultWyvernSpringTest`: extends `RelicVaultTestSupport`; connects in `JEST_HERALDHALLENT` mode to `http://localhost:9200`, index `dragonrider`, imports `test-dragonrider-features.xml`; waits 2 s via `enablePause()`.
- `PropertyStoreWyvernSpringTest`: extends `PropertyStoreTestSupport`.
- `EventRepositoryWyvernSpringTest`: extends `EventRepositoryTestSupport`.

## Gotchas
- All three classes are `@Ignore`d (some methods carry an extra `@Ignore`).
- The embedded node is local-only while the connection targets localhost:9200, so a real node on that port is likely needed (not verified).
