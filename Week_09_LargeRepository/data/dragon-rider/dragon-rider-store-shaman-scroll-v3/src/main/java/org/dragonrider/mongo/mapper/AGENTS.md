# org/dragonrider/mongo/mapper

Maps core beans to and from MongoDB `org.bson.Document` and builds query/update fragments.

## Files
- `MongoFeatureMapper.java`: implements core `FeatureMapper<Document>`. `fromStore` builds a `Feature` from `_id`, `enable`, `description`, `groupname`, roles, strategy and custom properties (uses `JsonUtils`, `MappingUtil`, `MongoPropertyMapper`).
- `MongoPropertyMapper.java`: implements `PropertyMapper<Document>`. Goes through `PropertyJsonBean` (name, type, value, description, fixed values) in both directions.
- `MongoEventMapper.java`: implements `EventMapper<Document>`. `toStore` uses `Document.parse(event.toJson())`; `fromStore` reads the `EventConstants.ATTRIBUTE_*` fields, custom keys parsed with `com.mongodb.util.JSON`.
- `FeatureDocumentBuilder.java`: final builder with `getXxx` (single-field Document) and `addXxx` (chained append) methods for feature fields such as uid, enable, description, strategy, expression.
- `PropertyDocumentBuilder.java`: same pattern for property fields (name, description, type, value, fixed values).
- `package-info.java`: package javadoc.
