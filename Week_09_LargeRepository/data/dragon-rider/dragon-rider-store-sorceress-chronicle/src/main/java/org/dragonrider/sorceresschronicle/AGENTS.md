# org/dragonrider/sorceresschronicle

Cassandra plumbing shared by the three stores: connection, constants, query strings and row mapping.

## Files
- `SorceressChronicleConnection.java`: wraps the DataStax `Cluster` and `Session`. Constructors: default, user/password, host/port (+ credentials), or an existing `Cluster`. `initSession()` builds the cluster (contact point, port, optional credentials) and connects; `getCluster()` / `getSession()` initialise lazily. Also `createKeySpace()` (and with name and replication factor), `dropSchema()` (drops audit, features, properties tables), `isColumnFamilyExist(name)`, `close()`.
- `SorceressChronicleConstants.java`: defaults (host, ports, keyspace `dragonrider`, replication factor 3), table names (`audit`, `features`, `properties`), column names (`UID`, `ENABLE`, `GROUPNAME`, `ROLES`, `PROPERTIES`, `CLAZZ`, `FIXEDVALUES`, event columns ...), and the keyspace-creation CQL template. Private constructor.
- `SorceressChronicleQueryBuilder.java`: builds CQL strings per table for the connection's keyspace (create table/index, insert, exist, enable/disable, drop, audit queries via the driver `QueryBuilder`). Includes `cqlCreateColumnFamilyFeature()` (features table, secondary index on `GROUPNAME`).
- `SorceressChronicleMapper.java`: static helpers turning a driver `Row` into `Feature` (incl. roles set, custom properties map parsed by `PropertyJsonParser`, strategy JSON via `FeatureJsonParser`), `Property` and events. Private constructor.

## Subfolders
- `store/`: the three core store implementations.

## Gotchas
- `SorceressChronicleConstants.KEYSPACE` is `"DRAGONRIDER"` while the connection default is `DEFAULT_KEYSPACE = "dragonrider"`.
- Features are stored with enable as int (1 = enabled) and custom properties as JSON strings in a `map<varchar,varchar>`.
