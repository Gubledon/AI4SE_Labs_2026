# resources

JAX-RS resource classes (REST endpoints, Swagger-annotated) plus a global exception mapper. All extend `AbstractResource`, which gets `DragonRider`, `UriInfo`, `Request`, `SecurityContext` via `@Context` and lazily exposes `getRelicVault()`, `getPropertyStore()`, `getRepo()` (event repository).

## Files (default `@RolesAllowed` role in brackets; roles are `READ` and `WRITE` from `DragonRiderWebConstants` in core)
- `AbstractResource.java`: base class with the injections above. `DragonRider` is injected by the HK2 binder in the codex module.
- `DragonRiderResource.java`: `/dragonrider` [READ]. GET status (`DragonRiderStatusApiBean`), GET `/security` (404 if no `AuthorizationsManager`), GET and POST `/check/{uid}` (plain-text boolean; POST takes form params into a `ToggleContext`, `IllegalArgumentException` -> 400). Saves the `SecurityContext` in `DRAGONRIDERSecurityContextHolder` before `check`.
- `RelicVaultResource.java`: `/dragonrider/store` [READ]. GET status, `/features` (all), `/groups` (built by grouping features), POST `/clear`, POST `/createSchema`, GET/POST `/cache` (404 when no cache proxy; POST clears the feature cache).
- `FeatureResource.java`: `/dragonrider/store/features/{uid}` [WRITE, GET is READ]. GET, PUT upsert (201 created / 204 updated, 400 when path uid differs from body uid), DELETE, and POST ops `enable`, `disable`, `grantrole/{role}`, `removerole/{role}`, `addGroup/{groupName}`, `removeGroup/{groupName}`. Toggle doctrine is built with `MappingUtil.instanceToggleDoctrine`.
- `GroupResource.java`: `/dragonrider/store/groups/{groupName}` [READ]. GET group content, POST enable/disable [WRITE].
- `PropertyStoreResource.java`: `/dragonrider/propertyStore` [READ]. Status, `/properties`, POST `/clear`, `/createSchema`, GET/POST `/cache` (POST clears property cache).
- `PropertyResource.java`: `/dragonrider/propertyStore/properties/{name}` [WRITE, GET is READ]. GET, PUT upsert, DELETE, POST `update`.
- `MonitoringResource.java`: `/dragonrider/monitoring`. GET overview (404 when no event repository) and GET `/{uid}`. No `@RolesAllowed`.
- `RuntimeExceptionMapper.java`: `@Provider`, maps dragonrider exceptions to HTTP: NotFound -> 404, AlreadyExist -> 409, Access exceptions -> 503, `WebApplicationException` status kept, others 500; body is plain text.
- `package-info.java`.

## Subfolders
- `domain/`: JSON/Swagger beans returned and accepted by the resources.

## Gotchas seen in code
- `PropertyResource.operationUpdate` reads its new value from `@PathParam("groupName")`, but its path has no such template, so it is likely null. Delete/update there throw `FeatureNotFoundException` (not the property one) for a missing property.
- `MonitoringResource.getFeatureMonitoring` computes start/end but never uses them, and `FeatureMonitoringApiBean(uid)` leaves `eventsPie` null, so `getEventsPie().getSectors()` would NPE.
- `PropertyStoreResource.getStatus` builds `CacheApiBean(getRelicVault())` (feature store, not property store).
- Access control is declared with `@RolesAllowed` but enforced only when the codex authorization filter is registered.
