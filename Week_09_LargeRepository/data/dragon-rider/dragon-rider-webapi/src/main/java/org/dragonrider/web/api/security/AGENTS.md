# security

Request-scoped security helpers for the REST API. The actual filters (authentication/authorization) live in `dragon-rider-webapi-gryphon-codex`.

## Files
- `DragonRiderSecurityContext.java`: `SecurityContext` + `Serializable` holding user name, auth scheme (`BASIC` or `APIKEY` constants) and a set of roles. `isUserInRole` checks that set; `isSecure()` always returns true. It logs at INFO on every principal/role lookup ("PRINCP", "TEST ROLE ...").
- `DRAGONRIDERSecurityContextHolder.java`: static `ThreadLocal<SecurityContext>` with `save()` / `getSecurityContext()`. `DragonRiderResource.check` saves the context so a thread-bound `AuthorizationsManager` (codex `DRAGONRIDERSecurityContextAuthenticationManager`) can read the current user. Nothing clears the ThreadLocal.
- `package-info.java`.
