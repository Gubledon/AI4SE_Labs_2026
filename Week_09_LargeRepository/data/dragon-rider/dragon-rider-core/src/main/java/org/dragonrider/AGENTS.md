# org.dragonrider

Root package. Holds the public facade `DragonRider` and the sub-packages that implement it.

## Files
- `DragonRider.java`: main entry point (builder-style, most mutators return `this`). It owns a `RelicVault` (feature store, default `InMemoryRelicVault`), a `PropertyStore` (default `InMemoryPropertyStore`), an optional `AuthorizationsManager`, an `EventRepository` (default `InMemoryEventRepository`) + `EventPublisher`, and a per-thread `ToggleContext` (ThreadLocal).
  - `check(featureId[, ctx])`: feature must be enabled, then permission check via `isAllowed` (only if an AuthorizationsManager is set; no permissions on feature means public), then the feature's `ToggleDoctrine.evaluate`. Result is published to audit as `checkOn`/`checkOff` when audit is enabled.
  - `checkOveridingStrategy(...)`: same but with a caller-supplied strategy. Note it always calls `isAllowed`, which is true when no auth manager is set.
  - Management: `enable/disable`, `enableGroup/disableGroup`, `createFeature/createProperty`, `delete/deleteProperty`, `importFeatures/importProperties`, `exportFeatures` (XML stream), `createSchema()`.
  - Switches: `autoCreate()` (unknown features are created disabled instead of throwing `FeatureNotFoundException`), `audit()`, `cache(DRAGONRIDERCacheManager)`, `stop()` (stops the event publisher if this object created it).

## Gotchas
- Initialisation is lazy: `getRelicVault()`, `getPropertiesStore()`, `getEventPublisher()` call a private `init()` that wraps the stores in `RelicVaultAuditProxy`/`PropertyStoreAuditProxy` when audit is on and unwraps them when off. `setEnableAudit` resets `initialized` so the next getter re-runs `init()`.
- `cache(cm)` replaces both stores with one `DragonRiderCacheProxy`.
- `DragonRider(InputStream)` only loads features (property store stays empty); `DragonRider(String xmlFile)` loads both from the classpath file.
- `getConcreteRelicVault()` / `getConcretePropertyStore()` unwrap audit and cache proxies.
- `setFileName` and `setAuthManager` are empty setters only for Spring XML namespace support.
- `version` comes from the jar manifest, so it is `null` when run from classes.

## Subfolders (one line each)
- `audit/`: events, async publisher, audit repositories, charts, audit proxies.
- `cache/`: cache proxy and cache manager abstraction with in-memory impl and polling refresher.
- `conf/`: XML parser and parsed config bean.
- `core/`: `Feature`, `RelicVault` (store interface), `ToggleDoctrine` (strategy interface), `ToggleContext`.
- `exception/`: runtime exceptions.
- `mapper/`: store<->Java mapper interfaces.
- `property/`: `Property<T>` and typed implementations; `multi/`, `store/`, `util/` below it.
- `security/`: authorization manager interface.
- `store/`: feature store implementations (in-memory, JDBC) and JDBC helpers; `kv/` for key/value drivers.
- `strategy/`: toggle strategies; `el/` (expressions), `time/` (dates and hours).
- `utils/`: static helpers.
- `web/`: config beans and constants for the web API / console (no servlet code here).
