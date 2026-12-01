# dragon-rider-webapi-gryphon-codex

Jersey 2 (JAX-RS 2.0) binding of the REST API defined in `dragon-rider-webapi`. It provides the `ResourceConfig` application base class, HTTP Basic / ApiKey authentication and `@RolesAllowed` authorization filters, an API-key validator filter, and HTTP client implementations of the feature store and property store (`RelicVaultHttp`, `PropertyStoreHttp`). "GryphonCodex" is the renamed Jersey 2 flavour.

## Files
- `pom.xml`: jar, parent `dragon-rider-parent` 1.8.3. Depends on `dragon-rider-webapi` (excluding `jsr311-api`), `javax.ws.rs-api` 2.0.1, `dragon-rider-utils-json`, Jackson 2.10.0 (xml, yaml, joda, jaxrs providers), Jersey client/common/server/media-json-jackson/servlet/grizzly connector, jersey test framework (grizzly2), grizzly-http-servlet 2.3.23, servlet-api 3.0.1 (provided), `swagger-jersey2-jaxrs`. Test deps: `dragon-rider-test`, spring-test, junit, mockito-all, logback. Surefire runs with `forkMode=always`, `-Xmx512M`, `testFailureIgnore=false`.

## Subfolders
- `src/main/java`: application base class, filters, security, client utils, HTTP stores.
- `src/test`: unit tests, Jersey integration tests (`*TestIT`), embedded Grizzly test, XML fixtures.

## Connections and gotchas
- Registered as a module in the root `pom.xml`. Resource classes come from `dragon-rider-webapi`; `ApiConfig` / `DragonRiderWebConstants` from `dragon-rider-core`.
- Test XML under `src/test/resources` still references `org.dragon-rider...` class names (hyphenated, not valid Java packages) from the rename.
