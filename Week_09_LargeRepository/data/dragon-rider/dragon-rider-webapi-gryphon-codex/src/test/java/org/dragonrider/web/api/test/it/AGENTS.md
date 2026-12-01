# it

Jersey integration tests (`JerseyTest`, in-memory Grizzly2) of the REST resources, one class per scenario.

## Files
- `AbstractWebResourceTestIT.java`: base class. Creates `DragonRider` from the test features file, wires `SampleDragonRiderJersey2Application`, enables traffic logging, builds the client via `ClientHttpUtils.buildJerseyClient()`. Exposes `APIPATH` (path of `DragonRiderResource`), `toJson`, and a shared `AssertDragonRider`.
- `SecuredJersey2Application.java`: app using `ApiConfigBuilder` with authentication + authorization. Creates api keys `123` and `456` and users `user` / `admin` with roles (`ROLE_USER`, `ROLE_ADMIN`; `ADMINISTRATOR`, `USER`).
- `DRAGONRIDERResource2TestIT`, `SecuredDRAGONRIDERResourceTestIT`: root resource, plain and secured.
- `RelicVaultResource2TestIT`, `FeaturesResource2TestIT`: store and feature listing.
- `FeatureResource2GetTestIT`, `...DeleteTestIT`, `...PostTestIT` (enable/disable/roles/groups ops), `...PutCreateTestIT`, `...PutUpdateAuth1/Auth2TestIT`, `...PutUpdateGroup1/Group2TestIT`: single-feature endpoints.
- `GroupResourceTestIT`, `GroupsResourceGetTestIT`: group endpoints.

## Gotcha
- `AbstractWebResourceTestIT.initDRAGONRIDER()` assigns `RelicVaultHttpTestIT.dragonrider` (not its own static field), so the static `dragonrider` field of the base class is only the one initialised at class load.
