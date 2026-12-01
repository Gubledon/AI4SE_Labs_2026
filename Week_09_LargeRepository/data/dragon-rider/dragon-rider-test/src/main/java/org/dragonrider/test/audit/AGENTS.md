# test/audit

Test support for the audit/event subsystem.

## Files
- `EventRepositoryTestSupport.java`: abstract JUnit base. `setUp()` builds a `DragonRider` with `InMemoryRelicVault` and `InMemoryPropertyStore` (both loaded from `test-dragonrider-features.xml`) and the repository returned by the abstract `initRepository()`. Subclasses only supply the `EventRepository`; the shared tests (publish events, hit counts, charts via `BarChart`/`TimeSeriesChart`, `EventQueryDefinition`) run for every implementation.

Example subclass: `InMemoryEventStoreTest` in `src/test`.
