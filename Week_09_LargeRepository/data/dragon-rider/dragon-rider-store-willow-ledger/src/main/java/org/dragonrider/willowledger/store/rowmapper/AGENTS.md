# org/dragonrider/willowledger/store/rowmapper

Spring `RowMapper` implementations that turn a `ResultSet` row into domain objects.

## Files
- `FeatureRowMapper`: row to core `Feature`.
- `CustomPropertyRowMapper`: row to a property (`Property<?>`); extends core `JdbcPropertyMapper`.
- `EventRowMapper`: row to audit `Event`; extends core `JdbcEventMapper`.
- `HitCountRowMapper`: row to `HitCountDto`.
- `RoleRowMapper`: `RowMapper<Integer>` for role rows.
- `package-info.java`: javadoc only.
