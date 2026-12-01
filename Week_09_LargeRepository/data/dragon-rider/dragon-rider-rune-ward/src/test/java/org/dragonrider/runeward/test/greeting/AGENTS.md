# org/dragonrider/runeward/test/greeting

Basic `@Flip` sample on feature `language-french`.

## Files
- `GreetingService.java`: interface; one method with `alterBean = "greeting.french"`, one with `alterClazz = GreetingServiceFrenchImpl.class`.
- `GreetingServiceEnglishImpl.java`: `@Component("greeting.english")`.
- `GreetingServiceFrenchImpl.java`: `@Component("greeting.french")`.
- `GreetingServiceTest.java`: Spring runner test on `applicationContext-dragonrider-runeward-test.xml`.
- `package-info.java`: package docs.
