# org.dragonrider.dragonhoard

Connectivity, constants and CouchDB view classes for the dragon-hoard store.

## Important files
- `DragonHoardConnection`: fluent builder/wrapper around the Ektorp HTTP client (`StdHttpClient`). Settings: url or host/port, db name, user/password, SSL, max connections, connection timeout, `createDatabaseIfNotExists`, and the type names for feature/property/event documents. `getDragonHoardConnector()` calls `initClient()` and returns the connector; `disconnect()` shuts the HTTP client down.
- `DragonHoardConstants`: defaults: db `dragonrider`, port 5984, SSL port 443, types `dragonrider_feature` / `dragonrider_property` / `dragonrider_event`.
- `DragonHoardFeatureView`, `DragonHoardPropertyView`, `DragonHoardEventView`: `DragonHoardRepositorySupport<T>` subclasses (Ektorp repository support) with a `@View(name = "all")` map function that selects documents by `doc.type`. Used by the stores for `getAll`, `get`, `add`, `update`, `remove`.

## Subfolders
- `document`: document beans.
- `store`: the three store implementations.

## Gotchas
- `DragonHoardFeatureView` emits `doc._rev` as the key; the property and event views emit `null`.
- In `initClient()`, a malformed URL is only logged, leaving the connector `null`. The `createDatabaseIfNotExists` call is commented out, so the flag has no effect.
- `disconnect()` throws a `NullPointerException` if `initClient()` was never called.
