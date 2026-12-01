# phoenixvault

Shared DynamoDB plumbing for the feature and property stores.

## Files
- `PhoenixVaultClient<T>`: abstract base of both table clients. Wraps `AmazonDynamoDB` and the document-API `DynamoDB`/`Table`. In the constructor it loads the config file (if on the classpath) through the abstract `loadProperties(Properties)` and then opens the table. Provides `deleteItem`, `getItem` (throws the subclass `notFoundException` when absent), `tableExists`, `deleteTable`. Subclasses implement `createTable`, `get`, `put`, `getAll`, `notFoundException`, `loadProperties`.
- `PhoenixVaultConstants`: interface with the config file name (`dragonrider-phoenixvault.properties`), config keys (`dragonrider.store.phoenixvault.{property|feature}.table.name|billing|billing.rcu|billing.wcu`), default RCU/WCU 5, default table names (`dragonrider-properties`, `dragonrider-features`), index name `dragonrider-feature-groups` and the DynamoDB attribute names (`name`, `currentValue`, `fixedValues`, `featureUid`, `groupName`, `enable`, `strategy`, `role`, `properties`).

## Subfolders
- `feature/`: feature store (RelicVault) client, mapper and store.
- `property/`: property store (EstateScroll) client, mapper and store.

## Gotchas
- `loadPropertiesIfExist` only runs in the (deprecated) constructor that takes a table name; all public constructors route through it, and it overrides the table name when the file is found.
- IOException while reading the config is only printed with `printStackTrace`.
