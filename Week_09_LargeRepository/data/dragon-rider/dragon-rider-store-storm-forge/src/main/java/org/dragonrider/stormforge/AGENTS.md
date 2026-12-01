# stormforge

Root package of the Hazelcast-based (storm-forge) backend.

## Files
- `CacheManagerStormForge`: extends `DragonRiderRuneCofferManager` (rune-coffer module). Holds a Hazelcast `Config` (`stormforgeConfig`). Constructors: no-arg (`new XmlConfigBuilder().build()`), `(String xmlConfigFileName, Properties)` (loads `ClasspathXmlConfig`), `(Config, Properties)`. `initCachingProvider(String)` creates a Hazelcast instance via `Hazelcast.newStormForgeInstance(config)` and wraps it with `HazelcastServerCachingProvider.createCachingProvider`. Throws `IllegalStateException` if config is null.

## Subfolders
- `store/`: feature store and property store built on rune-coffer.

## Gotchas
- A non-null `Properties` argument is applied with `System.setProperties`, replacing all JVM system properties.
