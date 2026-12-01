# store

Direction Spring -> DragonRider: store classes that read from Spring Cloud Config.

## Files
- `DragonRiderPropertyStoreSpringConfig`: extends core `AbstractPropertyStore` (the EstateScroll property store). Wraps a Spring `PropertySource<Property<?>>`. `existProperty`, `readProperty`, `readAllProperties` and `listPropertyNames` read from it. `createProperty`, `deleteProperty` and `clear` throw `UnsupportedOperationException` ("readOnly").
- `DragonRiderEnvironmentRepository`: implements Spring Cloud Config Server `EnvironmentRepository`. `findOne` is a TODO stub that returns null.

## Gotchas
- `listPropertyNames()` tests `propertySource.getClass().isAssignableFrom(EnumerablePropertySource.class)`, which is true only when the class is exactly `EnumerablePropertySource` or a supertype. A subclass such as `DragonRiderPropertySource` fails the test and the method returns an empty set.
