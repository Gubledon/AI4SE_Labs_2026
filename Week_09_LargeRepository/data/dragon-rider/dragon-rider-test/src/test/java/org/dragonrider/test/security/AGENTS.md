# test/security (tests)

## Files
- `AssertTest.java`: builds a `DragonRider` with in-memory vault/property store and a `DefaultAuthorisationManager` (perms PERM1, PERM2 of PERM1-3), then exercises `AssertDragonRider` assertions (user not allowed on feature `first`, property exists/does not exist, ...).
- `DefaultAuthorisationTest.java`: checks getters/setters/`toJson()` of `DefaultAuthorisationManager`.
