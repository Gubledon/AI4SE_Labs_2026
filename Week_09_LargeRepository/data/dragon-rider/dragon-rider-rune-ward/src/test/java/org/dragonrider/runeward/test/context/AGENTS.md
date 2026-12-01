# org/dragonrider/runeward/test/context

Sample for `@Flip` with a `ToggleContext`.

## Files
- `ContextService.java`: interface; methods annotated `@Flip(name = "context-french", alterBean = "context.french", ...)` (context location set in the annotation).
- `ContextServiceEnglishImpl.java`: `@Component("context.english")`.
- `ContextServiceFrenchImpl.java`: `@Component("context.french")`.
- `ContextStrategy.java`: extends `RevolvingDoctrine`; `evaluate` is true when the context has `user.settings.language == "french"`.
- `package-info.java`: package docs.
