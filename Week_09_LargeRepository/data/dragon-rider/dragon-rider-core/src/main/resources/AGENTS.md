# src/main/resources

Resources packaged in the jar.

## Files
- `dragon-rider-1.2.0.xsd`, `1.3.0.xsd`, `1.4.0.xsd`, `1.5.xsd`, `1.6.xsd`: XSD schemas of the XML config (`features`, `feature-group`, `feature`, `security/role`, `flipstrategy/param`, `properties`, `custom-properties`). `1.6` has target namespace `http://www.dragon-rider.org/schema/dragon-rider` and root `dragon-rider`.
- `schema-ddl.sql`: tables `DRAGONRIDER_FEATURES`, `DRAGONRIDER_ROLES` (FK to features), `DRAGONRIDER_CUSTOM_PROPERTIES` (FK to features), `DRAGONRIDER_PROPERTIES`, `DRAGONRIDER_AUDIT`.
- `schema-ddl-db2.sql`: DB2 variant using schema `CONFIGURATION` (`FEATURES`, `PROPERTIES`, `CUSTOM_PROPERTIES`, `ROLES`, `AUDIT`).
- `schema-drop.sql`: drops the five `DRAGONRIDER_*` tables in FK-safe order.

## Gotchas
- `conf/XmlParser` builds a plain DOM (no Schema set, DTDs disabled), so XSDs are not enforced when loading. Its export header still mentions `dragonrider-1.4.0.xsd` and a different namespace than the 1.6 XSD.
- Table names in the Java code come from `store/JdbcQueryBuilder` (prefix `DRAGONRIDER_`) and `JdbcStoreConstants`; keep the SQL here in sync when changing columns.
