# src

Standard Maven source root of the goblin-vault (HBase) store module.

## Subfolders
- `main`: production code and nothing else (no `resources` folder exists here).
- `test`: JUnit tests (all `@Ignore`d, need a live HBase-like cluster) and XML fixtures.
