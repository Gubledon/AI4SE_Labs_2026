# org/dragonrider/mongo/store

Store implementations on MongoDB collections. Entry points of the module.

## Files
- `RelicVaultMongo.java`: feature store, extends `AbstractRelicVault`. Holds a `MongoCollection<Document>` (default `dragonrider_feature` in db `dragonrider`). Constructors take `MongoClient` (+ db name, + collection name), `MongoDatabase`, or a `MongoCollection` (optionally with an XML file to import). Has `createSchema()` (creates the collection if missing) and `getFeaturesCollection()`. Enable/disable go through `updateStatus`. Uses `MongoFeatureMapper` and `FeatureDocumentBuilder`.
- `PropertyStoreMongo.java`: property store, extends `AbstractPropertyStore`. Same constructor options; default collection `dragonrider_property`. Uses `MongoPropertyMapper` and `PropertyDocumentBuilder`.
- `EventRepositoryMongo.java`: audit repository, extends `AbstractEventRepository`. `saveEvent` inserts the mapped event (default collection `dragonrider_event`). Hit-count, history, search, purge and audit-trail methods are placeholders returning empty maps/series or doing nothing; `getEventByUUID` returns null.
- `package-info.java`: package javadoc.

## Gotchas
- The no-arg constructors of the vault and property store leave the collection unset; initialisation then needs a client, else `IllegalStateException`.
