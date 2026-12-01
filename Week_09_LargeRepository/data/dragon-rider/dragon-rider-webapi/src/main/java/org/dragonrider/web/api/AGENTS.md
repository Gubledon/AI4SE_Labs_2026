# org/dragonrider/web/api

Top package of the REST API: shared Jackson and Swagger setup plus the three sub-packages.

## Files
- `DragonRiderJacksonMapper.java`: `@Provider` `ContextResolver<ObjectMapper>`; extends `DragonRiderCustomObjectMapper` (from `dragon-rider-utils-json`) and returns its `defaultObjectMapper`. Also registered on the client side by the codex module (`ClientHttpUtils`).
- `DragonRiderSwaggerConfiguration.java`: final class with a static block building a swagger `BeanConfig` (resource package `org.dragonrider.web.api.resources`, scan on, sets it as global `ScannerFactory` scanner). Its `getBeanConfig()` javadoc is a literal "TODO". The codex application builds its own BeanConfig and does not use this class.
- `package-info.java`: "Implementation of REST API using Jersey".

## Subfolders
- `resources/`: JAX-RS resource classes and exception mapper.
- `resources/domain/`: JSON beans (via `resources/`).
- `security/`: `SecurityContext` implementation and thread-local holder.
