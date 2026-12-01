# core

The central domain types.

## Files
- `Feature`: the toggle (serializable). Fields: uid, enable, description, group, `ToggleDoctrine`, permission (role) set, custom `Property` map. `enable()`, `disable()`, `toggle()`, `toJson()` (hand-built JSON via `utils/JsonUtils`). Copy constructor available.
- `RelicVault`: interface of the feature store (renamed "feature store"). CRUD (`create`, `read`, `readAll`, `update`, `delete`, `exist`), `enable/disable`, roles (`grantRoleOnFeature`, `removeRoleFromFeature`), groups (`enableGroup`, `disableGroup`, `existGroup`, `readGroup`, `addToGroup`, `removeFromGroup`, `readAllGroups`), `clear`, `importFeatures`, `createSchema`.
- `ToggleDoctrine`: interface of the flipping strategy (extends `Serializable`): `init(featureName, params)`, `getInitParams()`, `evaluate(featureName, RelicVault, ToggleContext)`. Implementations are in `strategy/`.
- `ToggleContext`: typed key/value bag passed to strategies (`addValue`, `getString/Boolean/Int/Double/Date`, `put*`, `containsKey`). The `required` flag on getters makes a missing key throw.

## Gotchas
- `Feature.fromJson(String)` is a stub that returns `null`.
- Implementations of `RelicVault` live in `store/` (in-memory, JDBC, key/value), `cache/` (proxy) and `audit/proxy/`.
