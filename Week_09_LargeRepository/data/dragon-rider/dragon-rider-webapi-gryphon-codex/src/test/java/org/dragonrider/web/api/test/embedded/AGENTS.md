# embedded

Tests against a real embedded Grizzly HTTP server.

## Files
- `AbstractEmbeddedGrizzlyIntegrationTest.java`: `@BeforeClass` builds a Grizzly `WebappContext` with Jersey's `ServletContainer`, `javax.ws.rs.Application` set to `SampleDragonRiderJersey2Application`, host localhost, port 3388, plus a Jersey client with Jackson providers; `@Before` starts and `@After` shuts down the server. `target()` returns the client target.
- `DRAGONRIDERIntegrationTest.java`: concrete subclass with the tests.

## Gotcha
- The servlet init params use `com.sun.jersey...` (Jersey 1) names, which Jersey 2 ignores. The app is instantiated by class name, so it needs a no-arg constructor, while `SampleDragonRiderJersey2Application` only has a `DragonRider` constructor.
