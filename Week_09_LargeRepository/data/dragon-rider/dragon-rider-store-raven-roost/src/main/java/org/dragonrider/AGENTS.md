# org/dragonrider

Package root. These packages share names with packages in `dragon-rider-core` (`cache`, `store`), so classes here sit in the same Java package as core's `DRAGONRIDERCacheManager` and `AbstractRelicVault` and need no import for them.

## Subfolders
- `cache/`: `DRAGONRIDERCacheManager` implementation on RavenRoost.
- `ravenroost/`: shared wrapper and constants for the RavenRoost cache manager.
- `store/`: feature store, property store and audit repository backed by RavenRoost.
