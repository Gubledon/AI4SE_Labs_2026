# security

Authentication and authorization for the REST API, driven by the static `ApiConfig` (core).

## Files
- `DragonRiderAuthenticationFilter.java`: `ContainerRequestFilter`. Lets `GET application.wadl` through. Reads the `Authorization` header: if it contains `apiKey` (`PARAM_AUTHKEY`) it validates the key against `apiConfig.getApiKeys()` and uses `getPermissions().get(key)` as roles; if it contains "BASIC" it decodes Base64 `user:password`, compares with `apiConfig.getUsers()` and loads roles from `getPermissions()`. Success sets a `DragonRiderSecurityContext` (from `dragon-rider-webapi`). Failures throw 401 with an HTML body.
- `DragonRiderAuthorizationFilter.java`: reads `@DenyAll` / `@PermitAll` / `@RolesAllowed` from the resource method (via injected `ResourceInfo`) and merges roles from class + method `@RolesAllowed`. 403 when none of the user's roles match.
- `DRAGONRIDERSecurityContextAuthenticationManager.java`: `AbstractAuthorizationManager` implementation reading user name and roles from the thread-local security context in `DRAGONRIDERSecurityContextHolder`.

## Gotchas seen in code
- Authentication: when the `Authorization` header is missing, `handleUnAuthorized` throws, so the later `auth.contains` is never reached. A missing user permission set would NPE (`perms.toArray()`).
- Authorization: `isRolesAllowed()` looks only at the method annotation, not the class. A method without its own `@RolesAllowed` is not checked at all, even if its class has one. And a non-`DragonRiderSecurityContext` falls through to allow.
- `DRAGONRIDERSecurityContextAuthenticationManager.listAllPermissions()` adds each map entry to itself and returns the empty local set, so it always returns an empty set.
- Both filters hold their config in static fields.
