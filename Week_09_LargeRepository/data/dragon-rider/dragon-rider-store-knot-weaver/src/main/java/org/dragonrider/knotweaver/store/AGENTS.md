# org/dragonrider/knotweaver/store

Core-facing store implementations. Entry points for this backend; both hold a `GraphDatabaseService` (constructor or `setGraphDb`).

## Files
- `RelicVaultKnotWeaver` extends `AbstractRelicVault` (feature store). Graph layout: a `DRAGONRIDER_FEATURE` node per feature, `PROPERTY_OF` edges from `DRAGONRIDER_FEATURE_PROPERTY` nodes, a `DRAGONRIDER_FLIPPING_STRATEGY` node linked by `STRATEGY_OF`, `MEMBER_OF` edges to `DRAGONRIDER_FEATURE_GROUP` nodes. Implements create/read/readAll/update/delete/enable/disable/clear, role grant/remove, and the full group API (`existGroup`, `readGroup`, `enableGroup`, `disableGroup`, `addToGroup`, `removeFromGroup`, `readAllGroups`). Groups are created on demand and orphan groups are deleted.
- `PropertyStoreKnotWeaver` extends `AbstractPropertyStore`. Standalone `DRAGONRIDER_PROPERTY` nodes. `updateProperty(Property)` is delete then create; `updateProperty(name, value)` validates the value against the stored property type first.
- `package-info.java`: Javadoc only.

## Gotchas
- `read` needs two queries because a feature with no relationships is not returned by the `--(all)` pattern.
- `update(Feature)` runs several separate transactions (core, strategy, groups, properties); it is not atomic.
- `createSchema` (feature store) creates uniqueness constraints; the property store's `createSchema` does nothing.
- Names and values are concatenated into Cypher; apostrophes will break the statements.
