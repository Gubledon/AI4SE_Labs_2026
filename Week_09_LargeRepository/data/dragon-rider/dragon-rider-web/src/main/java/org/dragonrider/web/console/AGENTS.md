# console

Small helpers left over from the console.

## Files
- `CustomMessageResolver`: Thymeleaf `IMessageResolver` that loads `dragonrider-messages[_lang].properties` from the classpath, caches per language, falls back to the default bundle, and renders missing keys as a red "<key> not found" span. A near-duplicate lives in `../thymeleaf`; the servlet imports the `thymeleaf` one.
- `ImageProvider`: singleton that loads an image, resizes it to 130x180 and returns base64, cached in a map.

## Gotchas
- Messages are looked up as `dragonrider-messages`, but the bundle files in resources are named `dragon-rider-messages*.properties` (with a hyphen), so the lookup does not match those names as written.
