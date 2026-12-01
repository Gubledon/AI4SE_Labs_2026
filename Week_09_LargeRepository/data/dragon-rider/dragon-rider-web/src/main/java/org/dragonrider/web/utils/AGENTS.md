# utils

Static helper classes.

## Files
- `FileUtils`: loads classpath resources as String (line by line, UTF-8) or byte array, trying `Class.getResourceAsStream`, then the class loader, then (per the code) the thread context loader; also has image helpers (BufferedImage/base64). Used by `StaticResourceController`.
- `WebUtils`: cookie lookup, session id, get/set session attribute (null value removes it). Used by `AbstractController` for language handling.
