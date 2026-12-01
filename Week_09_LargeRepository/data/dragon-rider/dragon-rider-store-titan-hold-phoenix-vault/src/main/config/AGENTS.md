# src/main/config

Table definitions for creating the DynamoDB tables manually (the Javadoc of the stores shows the same JSON with the AWS CLI `create-table` command). Not on the classpath.

## Files
- `create-feature-phoenix-vault-table.json`: table `dragonridergonriderfeatures`, hash key `featureUid` (S), attribute `groupName` (S), global secondary index `dragonridergonriderfeaturesgroup` on `groupName` (projection ALL), PROVISIONED 4 RCU / 4 WCU.
- `create-property-phoenix-vault-table.json`: table `dragonridergonriderproperties`, hash key `name` (S), PROVISIONED 4 / 4.

## Gotchas
- Table and index names here differ from the code defaults (`dragonrider-features`, `dragonrider-feature-groups`, `dragonrider-properties`). If you create tables by hand, either set the names in the config properties file or use the defaults; the attribute names must stay the same.
