# org/dragonrider/web/api

Entry point of the Jersey 2 server side. The same package name is used in `dragon-rider-webapi` (split package).

## Files
- `DragonRiderApiApplicationGryphonCodex.java`: abstract `ResourceConfig`. Subclasses implement `getWebApiConfiguration()` returning an `ApiConfig` (core). `init()` (called from the constructor) scans the package of `DragonRiderResource` (`org.dragonrider.web.api.resources`), registers an HK2 `DragonRiderBinder` that binds the `DragonRider` instance from the config, the two Jersey event listeners, then: if `isAutorize()` registers authentication + authorization filters; else if `isAuthenticate()` only authentication; else logs "No authentication nor authorization". If `isDocumentation()` it builds a swagger `BeanConfig` (host:port, base path `/<webContext>/api`, scheme http) and registers `ApiListingResource` and `SwaggerSerializers`.
- `package-info.java`: "Implementation of REST API using Jersey 2x".

## Subfolders
- `filter/`: API-key filter and Jersey event listeners.
- `security/`: authentication/authorization filters, auth manager.
- `utils/`: client HTTP helper.

## Gotchas
- `init()` runs inside the superclass constructor, so fields of a subclass (e.g. a `DragonRider` field initialised in the subclass) are not yet assigned when `getWebApiConfiguration()` is first called. The test apps assign their `DragonRider` in the subclass constructor, after `super()` has run.
- The filters keep their `ApiConfig` in static fields, so only one configuration per JVM is effective.
- `ApiKeyValidatorFilter` is not registered here.
