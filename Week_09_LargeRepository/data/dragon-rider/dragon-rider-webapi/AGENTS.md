# dragon-rider-webapi

JAX-RS REST API layer for DragonRider (feature toggles + properties). It holds the resource classes, JSON beans (ApiBeans), Jackson mapper, Swagger config and security context classes. It is JAX-RS-implementation neutral: the Jersey 2 wiring lives in `dragon-rider-webapi-gryphon-codex`.

## Files
- `pom.xml`: jar, parent `dragon-rider-parent` 1.8.3. Depends on `dragon-rider-core`, `dragon-rider-utils-json`, swagger (`swagger-annotations`, `swagger-jaxrs`), `jackson-annotations`, `jsr250-api`. `jsr311-api` is `optional` with the comment "Won't be included in GryphonCodex" (the codex module excludes it and uses `javax.ws.rs-api` 2.0.1 instead). junit is test scope; there is no `src/test` here.

## Subfolders
- `src/`: only `main/java` exists.

## Connections and gotchas
- Consumed by `dragon-rider-webapi-gryphon-codex` (declared in root `pom.xml` as a module). Constants (`DragonRiderWebConstants`) and `ApiConfig` come from `dragon-rider-core` (`org.dragonrider.web`), not from this module.
- Package `org.dragonrider.web.api` is also used by the codex module (split package across two jars).
- Domain types are renamed: `RelicVault` = feature store, `PropertyStore` = property store, `ToggleDoctrine` = flipping strategy.
