# mapper

Generic conversion interfaces between DragonRider objects and a store-specific representation, used by the key/value implementations in `store/kv`.

- `Mapper<JAVA_OBJ, STORE_OBJ>`: `toStore(bean)` and `fromStore(bean)`.
- `FeatureMapper<S>`: `Mapper<Feature, S>`.
- `PropertyMapper<S>`: `Mapper<Property<?>, S>`.
- `EventMapper<S>`: `Mapper<Event, S>`.

No implementations here. JDBC mapping is done by separate non-interface classes: `store/JdbcFeatureMapper`, `store/JdbcEventMapper`, `property/store/JdbcPropertyMapper`.
