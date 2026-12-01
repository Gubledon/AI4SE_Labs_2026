# org.dragonrider.dragonhoard.store

Store implementations on top of `DragonHoardConnection` and the view classes.

## Important files
- `RelicVaultDragonHoard` (extends `AbstractRelicVault`): feature CRUD, enable/disable, roles, groups. Features are serialized with `Feature.toJson()` and parsed with `FeatureJsonParser`.
- `PropertyStoreDragonHoard` (extends `AbstractPropertyStore`): property CRUD, parsed with `PropertyJsonParser`.
- `EventStoreDragonHoard` (extends `AbstractEventRepository`): `saveEvent` and `getEventByUUID` only.

## Gotchas
- `createSchema()` is a no-op in all three (schemaless DB).
- Groups are not queried in the database: `getFeatures(group)` loads all features and filters in memory. `getFeatures()` returns `null` on a `DragonHoardException`, which callers such as `readAll()` do not null-check.
- `PropertyStoreDragonHoard.getProperty(name)` scans all property documents; it does not set a document id on create.
- `EventStoreDragonHoard`: hit counts, usage history, search, audit trail and purge methods are "Not implemented" and return empty objects or do nothing. Its Javadoc says "for Mongo" (copy-paste leftover).
