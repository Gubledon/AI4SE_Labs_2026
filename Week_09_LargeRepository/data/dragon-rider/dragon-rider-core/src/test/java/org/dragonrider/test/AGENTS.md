# test

Top-level test package: tests of the `DragonRider` facade and `Feature`, plus the shared base classes and helpers used by all subpackages.

## Key files
- `AbstractDragonRiderTest`: base class. `@Before` builds Mockito mocks (`mockAuthManager` with permissions ROLEA/ROLEB, `mockFlipStrategy` always evaluating true), calls abstract `initDragonRider()`, and creates `assertDragonRider`. Extended by `DragonRiderTest`, `DragonRider_autocreate_multithreaded_Test`, and the strategy and security tests.
- `TestConstantsDragonRider`: interface of shared constants (F1..F4, G0/G1, ROLE_*, `EXPECTED_FEATURES_NUMBERS`, ...) that match the `dragon-rider.xml` / `ff-store.sql` fixtures.
- `AssertDragonRider`: assertion helper (`assertThatFeatureExist`, `...IsEnabled`, `...IsInGroup`, `assertThatStoreHasSize`, ...) wrapping a `DragonRider`.
- `DefinedPermissionSecurityManager`: test-only subclass of `AbstractAuthorizationManager`.
- `DragonRiderTest`, `DragonRiderInitializationTest`, `FeatureTest`, `DragonRider_autocreate_multithreaded_Test`: facade, init and feature model tests.

## Subfolders
- `audit/`: event repository, audit proxies, JDBC audit store.
- `cache/`: cache proxy and in-memory cache.
- `parser/`: XML parser and parameter utils.
- `property/`: property model and property stores.
- `security/`: authorization management.
- `store/`: feature store implementations (in-memory, JDBC).
- `strategy/`: toggle strategies (`el/` for expression language).
- `utils/`: utility tests plus `JdbcTestHelper`, `SqlScriptRunner`.
- `web/`: API config.

## Gotchas
- `DragonRiderTest` loads `"dragonrider.xml"` from the classpath; the fixture in `src/test/resources` is named `dragon-rider.xml`.
