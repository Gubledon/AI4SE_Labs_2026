# exception

Unchecked exceptions (all extend `RuntimeException`) thrown by the stores and `DragonRider`.

- Features: `FeatureNotFoundException`, `FeatureAlreadyExistException`, `FeatureAccessException` (store/IO failure), `GroupNotFoundException`.
- Properties: `PropertyNotFoundException`, `PropertyAlreadyExistException`, `PropertyAccessException`, `InvalidPropertyTypeException`.
- Audit: `AuditAccessException`.

`FeatureNotFoundException` is what `DragonRider.getFeature` catches when autocreate is on.
