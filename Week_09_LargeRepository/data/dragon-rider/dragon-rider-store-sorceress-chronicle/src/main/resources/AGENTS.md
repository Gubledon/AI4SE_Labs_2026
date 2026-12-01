# src/main/resources

## Files
- `ddl-create.-cql.sql`: reference CQL script (note the odd file name with `.-`). Creates a keyspace and the `features`, `properties` and `audit` tables, plus sample audit inserts and a query. Not loaded by code (the Java code builds its own DDL in `SorceressChronicleQueryBuilder`).

## Gotchas
- The script uses `dragon-rider` as keyspace name; a hyphen is not a valid unquoted CQL identifier, and the Java code uses `dragonrider`.
- Its `properties` table has no `FEAT_UID` column although `SorceressChronicleConstants` defines `COL_PROPERTY_FEATID`.
