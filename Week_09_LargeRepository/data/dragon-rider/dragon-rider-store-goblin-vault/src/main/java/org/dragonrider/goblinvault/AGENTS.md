# org/dragonrider/goblinvault

Package root of the HBase-backed store: connection handling and the table/column constants shared by the stores and mappers.

## Files
- `GoblinVaultConnection`: wraps a Hadoop `Configuration`. Constructors accept an XML file path, a ZooKeeper quorum and port, or a ready `Configuration`. Helpers: `createTable(name, families)` (skips if the table exists), `truncateTable` (disable then truncate), `listTablesName`, `checkGoblinVaultConfiguration` (throws `IllegalArgumentException` if the server is unreachable). Default quorum is `localhost:2181`.
- `GoblinVaultConstants`: ZooKeeper/master/region/REST/Thrift config keys and defaults; table names (`dragonrider_features`, `dragonrider_properties`, `dragonrider_audit`); column families (`f` core and `p` properties for features, `evt` for audit); column names as `String` and `byte[]` (`B_` prefix); `COLS_EVENT`, the set of all audit columns.

## Subfolders
- `mapper`: convert core beans to HBase `Put` and `Result` back.
- `store`: the three core-interface implementations.

## Notes
- Table names here differ from those in the module `README.MD`; constants are authoritative.
- Config key prefix is `goblinvault.` here, but the test site XML uses `goblin-vault.`.
