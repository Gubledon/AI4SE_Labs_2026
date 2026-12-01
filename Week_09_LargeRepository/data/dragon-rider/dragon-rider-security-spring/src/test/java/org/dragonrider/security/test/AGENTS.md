# org/dragonrider/security/test

JUnit 4 tests for `SpringSecurityAuthorisationManager`.

## Files
- `FlipSecurityTests.java`: builds a `SecurityContextImpl` with user `user1` / `ROLE_USER`, creates `new DragonRider("test-dragonrider-security-spring.xml")`, sets the manager, asserts `check("first")` is true and `check("third")` is false.
- `FlipSecurityTests2.java`: same assertions, but with `@RunWith(SpringJUnit4ClassRunner.class)` and `@ContextConfiguration("classpath:*applicationContext-dragonrider-security.xml")`. The Spring context is loaded but the test still builds its own `DragonRider` in `setUp`.

## Gotchas
- Both tests restore the original `SecurityContext` in `@After`.
- Config file names referenced in code (`test-dragonrider-...`, `applicationContext-dragonrider-...`) differ from the actual files in `src/test/resources` (`test-dragon-rider-...`, `applicationContext-dragon-rider-...`), a side effect of the rename. I did not check whether they still resolve.
