# org/dragonrider/runeward/test/noannotation

Beans declared only in XML (no `@Component`), so the advisor must find the bean name by scanning the context.

## Files
- `GreetingService2.java`: interface; `@Flip` on three methods (`alterBean = "greeting.noannotation.french"`, `alterClazz` French, `alterClazz` German on `language-german`).
- `GreetingServiceEnglishImpl2.java`, `GreetingServiceFrenchImpl2.java`, `GreetingServiceGermanImpl.java`: implementations. The English one also has its own `@Flip(name = "language-french", alterClazz = GreetingServiceGermanImpl.class)` on a method.
- `RuneWardWithoutAnnotationTest.java`: Spring runner test on `applicationContext-no-annotation.xml`, where `ff.advisor` and `ff.autoproxy` are declared as plain beans.
