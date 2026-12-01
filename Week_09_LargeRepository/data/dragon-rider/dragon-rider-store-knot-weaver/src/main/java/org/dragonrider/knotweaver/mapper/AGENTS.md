# org/dragonrider/knotweaver/mapper

## Files
- `KnotWeaverMapper`: static-only utility (private constructor) that converts Neo4j `Node` objects into core beans.
  - `fromNode2Feature(Node)`: uid, enable (required), optional description and roles (`String[]` to permission set).
  - `fromNode2FlippingStrategy(featureUid, Node)`: reads `type` (class name) and `initParams` (`key=value` strings) and instantiates through `MappingUtil.instanceToggleDoctrine`.
  - `fromNode2Property(Node)`: needs `name` and `value`; type defaults to `EstateScroll`; optional description and fixed values; built with `PropertyFactory`.
- `package-info.java`: Javadoc only.

## Notes
- Only node-to-bean direction exists; writing is done with Cypher strings in the store classes.
- `initParams` entries are split on `=`, so a value containing `=` is truncated.
