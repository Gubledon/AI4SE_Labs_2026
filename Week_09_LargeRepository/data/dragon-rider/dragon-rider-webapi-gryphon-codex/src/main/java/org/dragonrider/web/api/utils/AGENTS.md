# utils

## Files
- `ClientHttpUtils.java`: static helpers for the HTTP store clients. `buildJerseyClient()` registers swagger `JacksonJsonProvider` and `DragonRiderJacksonMapper`. `createRequest`/`invokeGetMethod`/`invokePostMethod`/`invokeDeleteMethod` add the `Authorization` header when given. `buildAuthorization4ApiKey` returns `apiKey=<key>`; `buildAuthorization4UserName` returns `" Basic <base64>"` (note the leading space). POST sends an empty text entity.
