# dragon-rider-store-goblin-vault

Maven module (jar, parent `dragon-rider-parent` 1.8.3) that persists features, properties and audit events in "GoblinVault", which is Apache HBase renamed: the code uses `hbase-client` (version property `goblin-vault.version` = 1.3.1) and ZooKeeper to find the cluster.

## Files
- `pom.xml`: depends on `dragon-rider-core`, `dragon-rider-utils-json`, `org.apache.hbase:hbase-client`; test deps `dragon-rider-test`, junit, logback. Compiles for Java 1.8.
- `README.MD`: HBase shell transcript showing the table layout (tables, column families `f` and `p`, sample rows).

## Subfolders
- `src/main/java`: store implementations, connection, mappers, constants (package `org.dragonrider.goblinvault`).
- `src/test`: tests and XML fixtures. All three test classes are `@Ignore`d (they need a live cluster).

## Core integration
- `RelicVaultGoblinVault` extends `AbstractRelicVault` (feature store).
- `PropertyStoreGoblinVault` extends `AbstractPropertyStore`.
- `EventRepositoryGoblinVault` extends `AbstractEventRepository` (audit).
- Mappers implement core `FeatureMapper<Put>`, `PropertyMapper<Put>`, `EventMapper<Put>`.

## Gotchas
- `README.MD` shows table names `dragon-rider_features` / `dragon-rider_properties`, but `GoblinVaultConstants` uses `dragonrider_features`, `dragonrider_properties`, `dragonrider_audit`. The code wins.
- `GoblinVaultConstants` reads ZooKeeper settings under keys `goblinvault.zookeeper.*`, while the test `goblin-vault-site.xml` uses `goblin-vault.zookeeper.*`. The keys do not match.
- Every store call opens and closes its own HBase `Connection`; nothing is pooled.
- `GoblinVaultConnection.checkGoblinVaultConfiguration()` calls `HBaseAdmin.checkGoblinVaultAvailable`; the name looks like a rename artifact of the upstream HBase method, so verify it before relying on it.
