# src/test/resources

Test fixtures for the goblin-vault store.

## Files
- `dragon-rider.xml`: sample data in the dragon-rider XML schema (`dragon-rider-1.4.0.xsd`): features `AwesomeFeature`, `first` (role USER, custom properties incl. fixed values), groups `GRP0`/`GRP1` (features `second`, `forth` with an expression toggle, `third`), and standalone properties `a` to `g`.
- `goblin-vault-site.xml`: Hadoop-style `<configuration>` with ZooKeeper quorum (`192.168.80.166`) and client port 2181, keys prefixed `goblin-vault.`.

## Note
- The fixture name does not match the `"dragonrider.xml"` string used by the ignored tests.
