# dragon-rider-store-dragon-hoard

Maven module (jar, parent `dragon-rider-parent` 1.8.3) that persists features (RelicVault), properties (EstateScroll) and audit events in a CouchDB-style document database. "DragonHoard" is the renamed CouchDB (default port 5984, default database name `dragonrider`), accessed through the Ektorp / LightCouch libraries.

## Important files
- `pom.xml`: depends on `dragon-rider-core`, `dragon-rider-utils-json`, `org.lightcouch:lightcouch` 0.2.0, `org.ektorp` + `org.ektorp.spring` 1.5.0, Lombok 1.18.10, commons-codec. Test deps: `dragon-rider-test`, spring-test, junit, mockito-all, testcontainers 1.11.2, logback.

## Subfolders
- `src/main/java/org/dragonrider/dragonhoard`: connection, constants, views; subpackages `document` and `store`.
- `src/test`: tests (mostly ignored or commented out) and `dragon-rider.xml`.

## How it connects to core
- `RelicVaultDragonHoard` extends `AbstractRelicVault`, `PropertyStoreDragonHoard` extends `AbstractPropertyStore`, `EventStoreDragonHoard` extends `AbstractEventRepository`.

## Gotchas
- Each store holds a `DragonHoardConnection` plus a view/repository object (`DragonHoard*View`); both must be passed to the constructor.
- Domain objects are stored as a JSON string inside a document with a `type` discriminator (`dragonrider_feature`, `dragonrider_property`, `dragonrider_event`).
