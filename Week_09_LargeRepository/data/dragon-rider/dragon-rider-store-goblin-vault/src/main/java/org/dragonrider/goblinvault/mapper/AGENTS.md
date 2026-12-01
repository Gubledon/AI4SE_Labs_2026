# org/dragonrider/goblinvault/mapper

Translate between core beans and HBase cells. Each class implements a core mapper interface with `Put` as the store type.

## Files
- `GoblinVaultFeatureMapper` (`FeatureMapper<Put>`): row key = feature uid. Family `f` holds UID, DESCRIPTION, ENABLE, GROUPNAME, ROLES (JSON), STRATEGY (JSON toggle doctrine); family `p` holds one column per custom property, value = property JSON. `fromStore(Result)` reverses this; the literal string `"null"` in GROUPNAME is turned back into `null`.
- `GoblinVaultPropertyMapper` (`PropertyMapper<Put>`): row key = property name; family `p` with UID, CLAZZ, VALUE, DESCRIPTION, FIXEDVALUES (JSON array). Rebuilds the property through `PropertyFactory.createProperty`.
- `GoblinVaultEventMapper` (`EventMapper<Put>`): row key = event uuid; family `evt` with UID, SOURCE, NAME, ACTION, TYPE, DURATION, HOSTNAME, USER, VALUE, DATE (yyyyMMdd), TIME (timestamp), KEYS (custom keys serialised by `MappingUtil`).

## Gotchas
- `fromStore(Put)` throws `NotImplementedException` on all three mappers; use the `Result` overload.
- The property mapper reuses the feature-properties family constant `B_FEATURES_CF_PROPERTIES` (`p`) for the standalone property table.
- `GoblinVaultEventMapper` holds a static non-thread-safe `SimpleDateFormat`.
