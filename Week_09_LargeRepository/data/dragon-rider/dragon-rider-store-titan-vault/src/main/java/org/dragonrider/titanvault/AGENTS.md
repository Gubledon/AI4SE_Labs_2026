# org/dragonrider/titanvault

Root package: connection handling and constants for the TitanVault (Couchbase-client based) backend.

## Files
- `TitanVaultConnection`: fluent wrapper around the Couchbase `Cluster`. Configure with `addNode(..)`, `nodes(..)`, `connectionString(..)`, `userName(..)`, `password(..)`, `featureBucketName/Password`, `propertyBucketName/Password`, `auditBucketName/Password`, `auditView`, `titanvaultEnvironment`. Cluster and buckets are opened lazily by `getCluster()`, `getFeaturesBucket()`, `getPropertiesBucket()`, `getAuditBucket()`. `disconnect()` and `closeBuckets()` clean up.
- `TitanVaultConstants`: default bucket names `dragonriderFeatures`, `dragonriderProperties`, `dragonriderAudit`, default audit view name (canonical name of `org.dragonrider.audit.Event`), plus Couchbase port numbers (8091, 8092, 11210, 11207, 11209, 11214).

## Subfolders
- `mapper/`: JsonDocument to Feature/Property conversion.
- `store/`: the store implementations.

## Gotchas
- `initCluster()` calls `authenticate(userName, password)` on every invocation when both are set, because the check sits outside the `titanvaultCluster == null` guard, and `getCluster()` calls it each time.
- Connection selection order: connection string, then node set, then default `CouchbaseCluster.create()`.
- Nothing here uses the audit bucket except the stub `EventRepositoryTitanVault`.
