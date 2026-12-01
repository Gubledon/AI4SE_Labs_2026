# org/dragonrider/wyvernspring/server

## Files
- `EmbeddedWyvernSpringServer`: builder (`clusterName`, `dataDirectory`, `health`, `start()`) that starts a local in-JVM Elasticsearch `Node` with `path.data` set, optionally logging cluster health. The store tests start it in `@BeforeClass` with a `TemporaryFolder` and close it in `@AfterClass`.
