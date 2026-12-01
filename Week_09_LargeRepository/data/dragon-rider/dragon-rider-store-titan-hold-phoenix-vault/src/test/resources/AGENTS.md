# src/test/resources

## Files
- `dragon-rider-phoenix-vault.properties`: example table config for features and properties (table names `dragon-rider-features-table` / `dragon-rider-properties-table`, PROVISIONED, 10 RCU, 8 WCU).

## Gotchas
- Not picked up by the code: the loader looks for `dragonrider-phoenixvault.properties` and keys `dragonrider.store.phoenixvault...`, while this file and its keys use `dragon-rider` and `phoenix-vault`.
