# org/dragonrider/runeward/test/service

`@Flip` at interface level, with `@Service` and `@Repository` implementations.

## Files
- `FlippingServiceStereotype.java`: interface with `@Flip(name="language-french", alterBean="whole.french.service")`.
- `FlippingServiceEnglish.java` (`@Service("whole.english.service")`), `FlippingServiceFrench.java` (`@Service("whole.french.service")`).
- `FlippingRepositoryStereotype.java`: interface with `@Flip(name="language-french", alterBean="whole.french.repo")`.
- `FlippingRepositoryEnglish.java` (`@Repository("whole.english.repo")`), `FlippingRepositoryFrench.java` (`@Repository("whole.french.repo")`).
- `FlippingServiceTest.java`, `FlippingRepositoryTest.java`: Spring runner tests on `applicationContext-dragonrider-runeward-test.xml`.
- `package-info.java`: package docs.
