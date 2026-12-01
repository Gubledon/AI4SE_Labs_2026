# dragon-rider-store-titan-hold-phoenix-vault

Feature store and property store on AWS DynamoDB ("titan-hold" = AWS, "phoenix-vault" = DynamoDB). Maven jar, parent `dragon-rider-parent` 1.8.3. The site doc says "store features and properties in a DynamoDB store".

## Technology
AWS SDK v1 `aws-java-sdk-dynamodb` 1.11.507 (property `titan-hold.sdk.phoenix-vault.version`), DynamoDB document API (`DynamoDB`, `Table`, `Item`), `httpclient`, `slf4j-api`.

## Files
- `pom.xml`: depends on `dragon-rider-core`, `dragon-rider-utils-json`, the DynamoDB SDK, httpclient, slf4j-api; test deps `dragon-rider-test`, junit, logback, mockito, spring-test. It also declares `cloud.localstack:localstack-utils` 0.1.18 without a test scope.

## Subfolders
- `src/main/java`: clients, mappers and the two stores (`org.dragonrider.phoenixvault`).
- `src/main/config`: JSON table definitions for creating the tables by hand.
- `src/site`: Maven site docs.
- `src/test`: Docker/localstack integration tests (ignored) and a properties fixture.

## Entry points and core connection
- `feature/RelicVaultPhoenixVault` extends core `AbstractRelicVault` (feature store).
- `property/PropertyStorePhoenixVault` extends core `AbstractPropertyStore` (property store).
- Mappers implement core `FeatureMapper<Item>` and `PropertyMapper<Item>`; JSON parsing uses `dragon-rider-utils-json` (`FeatureJsonParser`, `PropertyJsonParser`, `JsonUtils`).

## Behaviour and gotchas
- Both stores create their table in the constructor when it does not exist (`createSchema()`); `clear()` deletes and recreates the table.
- Table names and billing come from the classpath file named in `PhoenixVaultConstants.CONFIG_FILE` (`dragonrider-phoenixvault.properties`) with keys `dragonrider.store.phoenixvault.{feature|property}.table.*`. Constructors that take a table name are `@Deprecated`.
- Rename mismatch: the test fixture is `dragon-rider-phoenix-vault.properties` with keys `dragon-rider.store.phoenix-vault...`, which do not match the constants.
- `RelicVaultPhoenixVault.update` is delete then create.
