# filter

JAX-RS request filter for API-key checks and Jersey monitoring listeners.

## Files
- `ApiKey.java`: POJO (userId, value, expirationTime). Its javadoc says it provides neither authentication nor authorization.
- `ApiKeyValidatorFilter.java`: `ContainerRequestFilter`. Requires header `X-DRAGONRIDER-APIKEY`; throws `WebApplicationException` 401 when missing, unknown, or expired. Keys are in a static map set via constructor or `setValidApiKeysMap`. `getExpirationTime()` is dereferenced without a null check, so a key without expiry would NPE. Not registered by `DragonRiderApiApplicationGryphonCodex`; it must be registered by the application if wanted. Tested in `ApiKeyValidatorFilterTest`.
- `JerseyApplicationEventListener.java`: `ApplicationEventListener` logging init events; creates a `JerseyRequestEventListener` per request.
- `JerseyRequestEventListener.java`: logs `ON_EXCEPTION` events at ERROR (URI, exception type, message), other events at DEBUG. Both listeners are registered in the application `init()`.
