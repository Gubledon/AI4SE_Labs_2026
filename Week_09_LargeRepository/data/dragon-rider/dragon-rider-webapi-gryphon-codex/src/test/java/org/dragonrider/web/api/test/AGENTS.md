# api/test

Unit tests and the sample application used by all server-side tests.

## Files
- `SampleDragonRiderJersey2Application.java`: concrete `DragonRiderApiApplicationGryphonCodex`; `ApiConfig` with documentation on, host localhost, port 3388, web context `webapi`, no security. Takes a `DragonRider` in its constructor.
- `ApiKeyBeanTest.java`, `Base64EncodingTest.java`, `JacksonMarshallingTest.java`: small unit tests (ApiKey bean, Base64 handling, JSON marshalling).

## Subfolders
- `embedded/`: full Grizzly server test.
- `filter/`: tests of the API-key, authentication and authorization filters.
- `it/`: Jersey integration tests per resource, plus the secured application.

## Gotcha
- The sample app initialises `private DragonRider dragonrider = new DragonRider()` in the subclass, but the superclass constructor already called `getWebApiConfiguration()` once before it was set (so that first config holds a null instance).
