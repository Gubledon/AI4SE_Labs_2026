# utils

Static helper classes (no state, most have hidden constructors).

- `Util`: argument assertions (`assertHasLength`, `assertParamHasLength`, `assertNotNull`, `assertEvent`...), collection helpers (`join`, `asCollection`, `isCollection`, `set`, `list`), random element, colour gradient generators for charts.
- `JsonUtils`: hand-written JSON output (no Jackson in main code): `valueAsJson`, `collectionAsJson`, `mapAsJson`, `cacheJson`, `permissionsAsJson`, `toggledoctrineAsJson`, `customPropertiesAsJson`. Used by `Feature.toJson`.
- `MappingUtil`: parameter map <-> string (`fromMap`, `toMap`), property type name mapping, and `instanceToggleDoctrine(uid, className, params)` (reflection creation of strategies; `setClassLoader` to override the loader).
- `JdbcUtils`: JDBC helpers: `isTableExist`, `executeUpdate`, `buildStatement`, close/rollback helpers. Used by `RelicLedger`, `EstateLedger`, `SettlementLedger`.
- `IOUtil`: `resolveHostName()` (JDK lookup, behaviour switch `setUseInetAddress`).
- `GeneratorUtils`: generates Java interface source with constants for existing feature ids (`generateInterfaceConstantsSource`, `exportInterfaceConstants`, `generateInterfaceConstantFile`). Needs a `DragonRider`.
- `TimeUtils`: today / tomorrow midnight timestamps.
- `OptionalEx`: small helper around `Optional.ifPresent` (Java 8 style).
