# org/dragonrider/test

Package `org.dragonrider.test`: top-level test helpers plus one subpackage per tested area.

## Files
- `AssertDragonRider.java`: fluent assertion helper wrapping a `DragonRider` instance (`assertThatFeatureExist`, property existence checks, authorisation checks such as `assertThatCurrentUserIsNotAllowedOnFeature`). Has `setPause(int)` to sleep between assertions (`waitSomeSeconds`).
- `TestsDragonRiderConstants.java`: shared dataset constants (feature names `first`, `second`, `third`, `forth`, `AwesomeFeature`; groups `GRP0`/`GRP1`; roles `USER`, `ADMINISTRATOR`, `BETA-TESTER`; `EXPECTED_FEATURES_NUMBERS = 5`; `TEST_FEATURES_FILE`). Private constructor.
- `package-info.java`: package docs.

## Subfolders
- `audit/`: base class for event repository tests.
- `cache/`: base class for cache manager tests.
- `propertystore/`: base class for property store (EstateScroll store) tests.
- `security/`: `AuthorizationsManager` test double.
- `store/`: base class for feature store (RelicVault) tests.

## Gotcha
`TEST_FEATURES_FILE` and the tests use `test-dragonrider-features.xml`, but the file shipped in `src/main/resources` is `test-dragon-rider-features.xml` (rename artefact). No file with the first name exists in the repo, so resolution depends on other modules.
