# dragon-rider-store-council-seal

Maven module (jar, parent `dragon-rider-parent` 1.8.3) that persists features (RelicVault) and properties (EstateScroll) in a Consul key/value store. "CouncilSeal" is the renamed Consul.

## Important files
- `pom.xml`: depends on `dragon-rider-core`, `dragon-rider-utils-json`, `com.orbitz.consul:consul-client` (0.14.0), Jackson 2.10.0. Test deps: `dragon-rider-test`, `embedded-consul` (0.3.1), junit, logback. Compiles for Java 1.8.

## Subfolders
- `src/main/java/org/dragonrider/councilseal`: connection wrapper and key constants, plus the `store` package.
- `src/test`: tests and test resources (all tests are `@Ignore`d).

## How it connects to core
- Implements `org.dragonrider.store.kv.KeyValueDriver<String,String>` (`CouncilSealConnection`) and reuses the generic `KeyValueRelicVault` / `KeyValuePropertyStore` from core. No custom store logic lives here.

## Gotchas
- Features and properties are stored as JSON strings under `DRAGONRIDER/FEATURES/<name>` and `DRAGONRIDER/PROPERTIES/<name>`, with comma-separated name lists under `DRAGONRIDER/FEATURES_DICTIONARY` and `DRAGONRIDER/PROPERTIES_DICTIONARY`.
- Needs a reachable Consul agent: the connection constructor reads cluster peers immediately.
