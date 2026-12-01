# org/dragonrider/runeward/test/goodbye

Sample service flipped on feature `language-english`.

## Files
- `GoodbyeService.java`: interface; methods alternate `@Flip(... alterBean = "goodbye.english")` and `@Flip(... alterClazz = GoodbyeServiceEnglishImpl.class)`.
- `GoodbyeServiceEnglishImpl.java`: `@Component("goodbye.english")`.
- `GoodbyeServiceFrenchImpl.java`: `@Component("goodbye.french")`.
- `package-info.java`: package docs.

No test class here; it is exercised from other tests.
