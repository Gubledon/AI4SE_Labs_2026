# property/util

- `PropertyFactory`: builds `Property<?>` objects. `createProperty(name, javaValue)` picks the class from a static map (Byte, Short, Integer, Long, Double, Boolean, Float, BigInteger, BigDecimal, `LogLevel`, String -> `EstateScroll`), plus Date, Calendar, existing `Property`, and arrays/collections (joined with `,` into an `EstateScroll`). Other overloads take the class name as string with value, description and fixed values, or a `PropertyJsonBean`. Throws `IllegalArgumentException` for unsupported types.
- `PropertyJsonBean`: serializable bean (extends `BasePropertyBean`) used to carry a property over JSON, converted back by `PropertyFactory.createProperty(PropertyJsonBean)`.
