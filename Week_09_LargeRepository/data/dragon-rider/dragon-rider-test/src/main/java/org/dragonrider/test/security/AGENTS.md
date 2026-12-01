# test/security

Test double for the security extension point.

## Files
- `DefaultAuthorisationManager.java`: simple `AuthorizationsManager` implementation backed by two `Set<String>` (current user permissions, all permissions) and an optional user name. Constructors: no-arg, `(user, all)`, `(user, all, userName)`. Has setters `setCurrentUserPermissions` / `setAllPermissions`.
- `package-info.java`: package docs.

Used by `AssertTest` and `DefaultAuthorisationTest` in `src/test`, and by `AssertDragonRider` authorisation assertions.
