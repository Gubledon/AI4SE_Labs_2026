# org/dragonrider/security

Package `org.dragonrider.security`: bridges dragon-rider permissions to Spring Security.

## Files
- `SpringSecurityAuthorisationManager.java`: extends `AbstractAuthorizationManager` (from `dragon-rider-core`).
  - `getCurrentUserPermissions()`: reads `SecurityContextHolder.getContext().getAuthentication()` and returns the granted authority strings as a `LinkedHashSet`; empty set for an `AnonymousAuthenticationToken`.
  - `listAllPermissions()`: just delegates to `getCurrentUserPermissions()`.
  - `getCurrentUserName()`: `auth.getName()`, or the literal `"anonymous"` for anonymous tokens.
- `package-info.java`: Javadoc and license header only. Its license header says `dragonrider-core` (copy-paste).

## Gotchas
- There is no null check on the `Authentication`. If the security context holds none, `auth.getAuthorities()` / `auth.getName()` throw NullPointerException (null is not an `AnonymousAuthenticationToken`).
- Set it on a `DragonRider` via `setAuthorizationsManager(...)` or the `authorizationsManager` bean property.
