# thymeleaf

Thymeleaf integration pieces.

## Files
- `CustomMessageResolver`: the message resolver actually registered in `DragonRiderServlet`; reads `dragonrider-messages[_lang].properties` from the classpath (same logic as `../console/CustomMessageResolver`).
- `DRAGONRIDERDialect`: empty `AbstractDialect` subclass (name only, no processors registered).
- `DragonRiderEnableAttrProcessor` / `DragonRiderDisableAttrProcessor`: conditional-visibility attribute processors with protected constructors. The enable one builds `new DragonRider()` and calls `check(feature)` on it instead of using the shared instance, so it would not see the real store. Neither is wired to the dialect or engine in this module.

## Gotchas
- The dialect is not added to the `TemplateEngine`, so `th:`-style feature attributes are not active.
