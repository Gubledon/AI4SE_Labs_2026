# jersey2/store

Remote stores: they implement the core store contracts by calling the REST API of another DragonRider instance with a Jersey client.

## Files
- `RelicVaultHttp.java`: extends `AbstractRelicVault` (feature store). Constructors: none, `(rootApiUrl)`, `(rootApiUrl, apiKey)`, `(rootApiUrl, username, password)`. Targets `<url>/store/features` and `<url>/store/groups` (`RESOURCE_STORE`, `RESOURCE_FEATURES`, `RESOURCE_GROUPS`). 404 maps to `FeatureNotFoundException`, other non-OK codes to `FeatureAccessException`. Features are parsed with `FeatureJsonParser` from `dragon-rider-utils-json`.
- `PropertyStoreHttp.java`: extends `AbstractPropertyStore`. Same constructor set; targets `<url>/propertyStore/properties` and maps errors to `Property*Exception`. Uses `PropertyApiBean` and `PropertyJsonParser`.

## Notes
- `rootApiUrl` must already include the API root (tests use `http://localhost:9998/dragonrider` in code and `http://localhost:9998/dragon-rider` in `test/resources/spring-context.xml`).
- Client is created lazily by `getJerseyClient()` and never closed.
