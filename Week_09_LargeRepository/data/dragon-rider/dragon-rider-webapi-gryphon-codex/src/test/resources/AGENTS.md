# src/test/resources

XML fixtures for tests.

## Files
- `dragon-rider.xml`: feature definitions (`sayHello`, `sayGoodBye`, group `Groupe1` with `feat1`/`feat2` (role `Users`), group `strategies` with `feat3`..`feat7` using expression, release-date, ponderation, client-filter and server-filter strategies).
- `spring-context.xml`: Spring bean `DragonRider` with a `RelicVaultHttp` store pointing to `http://localhost:9998/dragon-rider`.
- `test-WebApi-context.xml`: Spring beans with an `InMemoryRelicVault` (location `test-WebApi-dragon-rider.xml`, a file not present here) and a `RelicVaultResource` bean.

## Gotchas
- Class names in the XML use `org.dragon-rider...` (with a hyphen) and `flipstrategy`/`RelicVaultResource` in package `org.dragon-rider.web.resources`; they are rename leftovers and do not match the actual `org.dragonrider...` classes. Nothing in the Java tests read here loads them directly.
