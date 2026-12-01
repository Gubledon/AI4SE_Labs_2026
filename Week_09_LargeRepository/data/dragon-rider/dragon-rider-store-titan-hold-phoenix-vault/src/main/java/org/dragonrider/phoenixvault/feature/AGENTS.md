# feature

DynamoDB-backed feature store (RelicVault).

## Files
- `RelicVaultPhoenixVault`: public store, extends `AbstractRelicVault`. Constructors: no-arg (default client), `(AmazonDynamoDB)`, plus deprecated variants with a table name. Implements create/read/readAll/delete/update/enable/disable, groups (`addToGroup`, `readGroup`, `enableGroup`, ...) and permissions (`grantRoleOnFeature`, `removeRoleFromFeature`), `createSchema`, `clear`. Package-private `clearData()` is for tests.
- `FeaturePhoenixVaultClient`: extends `PhoenixVaultClient<Feature>`, key `featureUid`. Table creation with a global secondary index on `groupName`; scans, group queries via the index, update expressions for enable, roles and group.
- `FeaturePhoenixVaultMapper`: implements `FeatureMapper<Item>`. Maps `Feature` to/from a DynamoDB `Item`: uid, enable, description, group, toggle strategy as JSON, roles as a string set, custom properties as a map of JSON strings.

## Gotchas
- `update(Feature)` is delete + create (a commented-out `getClient().update` remains).
- Empty strings are removed from the role set before saving because DynamoDB sets cannot hold them (mutates `feature.getPermissions()`).
- Group lookups throw `GroupNotFoundException` when the query result is empty; `existGroup` relies on it.
