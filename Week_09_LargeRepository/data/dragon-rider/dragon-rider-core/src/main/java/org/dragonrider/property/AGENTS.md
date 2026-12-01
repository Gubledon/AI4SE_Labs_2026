# property

Typed configuration properties (the "property store" side of the library, next to feature toggles).

## Files
- `Property<T>` (abstract, serializable): name, description, value `T`, optional `fixedValues` set, `readOnly` flag, `type` (class name, used for JSON and persistence). Constructors take the value as `String` and call the abstract `fromString`. `asString()` gives the text form.
- `EstateScroll`: the plain `Property<String>` (renamed string property). `PropertyFactory` maps `String.class` to it.
- Typed subclasses: `PropertyBoolean`, `PropertyByte`, `PropertyShort`, `PropertyInt`, `PropertyLong`, `PropertyFloat`, `PropertyDouble`, `PropertyBigInteger`, `PropertyBigDecimal`, `PropertyDate`, `PropertyCalendar`, `PropertyInstant`, `PropertyLocalDateTime`, `PropertyClass`, `PropertyLogLevel` (inner enum `LogLevel` TRACE..FATAL).
- `BasePropertyBean`: simple bean base for JSON-style property data (parent of `util/PropertyJsonBean`).

## Subfolders
- `multi/`: list/set/map/collection properties.
- `store/`: `PropertyStore` interface and implementations.
- `util/`: `PropertyFactory` and JSON bean.

## Gotchas
- Values are persisted as strings with the class name in `CLAZZ`; add a new property type by subclassing `Property<T>`, implementing `fromString`, and registering it in `property/util/PropertyFactory` if it should be built from a Java value.
