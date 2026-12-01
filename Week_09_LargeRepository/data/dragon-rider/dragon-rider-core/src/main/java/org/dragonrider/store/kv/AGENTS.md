# store/kv

Building blocks for stores on top of any key/value database. A separate module supplies the `KeyValueDriver` and mappers.

## Files
- `KeyValueDriver<K, V>`: minimal driver contract. `existKey`, `deleteKey`, `putValue`, `getValue`; feature key helpers and a feature-name registry (`getFeatureKey`, `registerFeature`, `getFeatureList`...); the same for properties; audit key helpers (`getHitCountKey`, `getMissKey`, `getAuditTrailKey`).
- `KeyValueRelicVault<VALUE>` (abstract): feature store using a driver plus a `FeatureMapper<VALUE>`. `exist` checks the feature key, `read` throws `FeatureNotFoundException`, `update` requires an existing feature.
- `KeyValuePropertyStore<VALUE>`: property store using a driver plus a `PropertyMapper<VALUE>`. `createProperty` throws `PropertyAlreadyExistException` on duplicates.
- `KeyValueEventRepository<VALUE>`: audit repository using a driver plus an `EventMapper<VALUE>`. `saveEvent` writes to the hit, miss or audit-trail key depending on the action.

## Gotchas
- `KeyValueEventRepository` only implements saving. `getEventByUUID`, `getFeatureUsageHitCount`, `getFeatureUsageHistory`, `searchFeatureUsageEvents` and others return `null` (seen in the first methods); do not assume queries work without checking each one.
