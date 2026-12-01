# org/dragonrider/runeward/cglib

Checks that `@Flip` still works when another aspect forces CGLIB class proxies.

## Files
- `AspectConfiguration.java`: `@Configuration` with `@EnableAspectJAutoProxy(proxyTargetClass = true)`.
- `Aspect.java`: `@Aspect` component, an `@Around` pass-through on `execution(* org.dragonrider..*.*(..))`.
- `FeatureAdvisorCGLIBTest.java`: Spring runner test on `applicationContext-dragonrider-runeward-test.xml`.
