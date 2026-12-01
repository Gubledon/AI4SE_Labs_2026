# filter

Unit tests for the filters in `src/main/.../api/filter` and `.../api/security`.

## Files
- `ApiKeyValidatorFilterTest.java`: tests `ApiKeyValidatorFilter` (missing, invalid, expired key).
- `SecurityAuthenticationFilterTest.java`: tests `DragonRiderAuthenticationFilter`.
- `SecurityAuthorizationFilterTest.java`: tests `DragonRiderAuthorizationFilter` using `MockResourceClass`.
- `MockResourceClass.java`: sample class annotated `@RolesAllowed("USER")` with methods `denyAll` (`@DenyAll`), `permitAll` (`@PermitAll`), `user` (`@RolesAllowed("USER")`) and `nothing` (no annotation), used to exercise JSR 250 handling.

The tests use Mockito (`mockito-all`).
