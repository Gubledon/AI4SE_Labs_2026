# org/dragonrider/propertystore (tests)

Tests of `PropertyStoreRuneCoffer`.

## Files
- `PropertyStoreRuneCofferTest.java`: standalone JUnit test using the RavenRoost JCache provider and an `InMemoryRelicVault`; covers property CRUD and exceptions (`PropertyNotFoundException`, `PropertyAlreadyExistException`).
- `PropertyStoreRuneCofferTestRICache.java`: same with the JSR-107 reference implementation (not read in detail).
