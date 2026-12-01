# org/dragonrider/willowledger/store/dto

Data transfer objects for the JDBC store.

## Files
- `HitCountDto`: serializable pair of a column name and a core `MutableHitCount`. Produced by `HitCountRowMapper` for audit hit-count queries in `AuditLedger`.
