# org/dragonrider/test/store

Tests for the Mongo stores and mappers.

## Files
- `RelicVaultMongoCollectionCore1Test.java`: extends `RelicVaultTestSupport`; uses a JUnit `FongoRule` and builds `RelicVaultMongo` on the Fongo collection `dragonrider`, importing `dragonrider.xml`. Contains a helper for a real MongoDB connection (localhost:22012, MongoCR credentials).
- `PropertyStoreMongoCollectionCore1Test.java`: extends `PropertyStoreTestSupport`; `PropertyStoreMongo` on a Fongo collection with `test-dragonrider-features.xml`; also checks `PropertyDocumentBuilder` getters.
- `DBObjectBuilderTest.java`: checks `FeatureDocumentBuilder` getters and a `MongoEventMapper` toStore/fromStore round trip.
