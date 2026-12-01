# test/propertystore

Test support for property stores (EstateScroll store).

## Files
- `PropertyStoreTestSupport.java`: abstract JUnit base. `setUp()` creates a `DragonRider`, sets the store from abstract `initPropertyStore()` and keeps it as `testedStore` (via `getConcretePropertyStore()`). Also holds an `InMemoryRelicVault` as `defaultStore`. Contains shared create/read/update/delete tests for `Property` types (`EstateScroll`, `PropertyDate`, `PropertyLogLevel`) and checks `PropertyAlreadyExistException` / `PropertyNotFoundException`.
- `package-info.java`: package docs.

Example subclass: `InMemoryPropertyStoreTest` in `src/test` (overrides some tests such as `existfilled`).
