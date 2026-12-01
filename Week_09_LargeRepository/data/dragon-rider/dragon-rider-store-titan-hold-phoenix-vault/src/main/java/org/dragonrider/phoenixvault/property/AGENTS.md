# property

DynamoDB-backed property store (EstateScroll).

## Files
- `PropertyStorePhoenixVault`: public store, extends `AbstractPropertyStore`. Constructors: no-arg, `(AmazonDynamoDB)`, plus deprecated ones with a table name. `createProperty` rejects existing names (`PropertyAlreadyExistException`); `updateProperty(name, value)` first reads the property and calls `setValueFromString` to validate the type, then updates `currentValue`. Also `createSchema` and `clear` (delete and recreate table).
- `PropertyPhoenixVaultClient`: package-private, extends `PhoenixVaultClient<Property<?>>`, key `name`. Table creation, `getAll`, `getAllNames`, `updateProperty`, config loading.
- `PropertyPhoenixVaultMapper`: implements `PropertyMapper<Item>`. Stores name, `currentValue` (string), type, optional description and fixed values as a string set; rebuilds the property with core `PropertyFactory.createProperty`.

## Gotchas
- Fixed values are stored as strings and re-created from strings on read.
