# org/dragonrider/runeward

Package `org.dragonrider.runeward`: annotation-driven feature toggling ("rune ward") on Spring beans via AOP.

## Files
- `Flip.java`: runtime annotation for methods or types (`@Inherited`). Attributes: `name` (feature id, required), `toggledoctrine` (override strategy class), `flippingInitParams` (JSON init params for it), `contextLocation` (default `NONE`), `alterClazz`, `alterBean`.
- `ContextLocation.java`: enum `NONE`, `PARAMETER` (first method parameter that is a `ToggleContext`), `DRAGONRIDER` (context from `DragonRider.getCurrentContext()`).
- `FeatureAdvisor.java`: `@Component("ff.advisor")` AOP Alliance `MethodInterceptor`. Looks up `@Flip` on the method, then the declaring interface, then the target class. Checks the feature via `DragonRider.check(...)` or `checkOveridingStrategy(...)`. If on, invokes the `alterBean` (by bean name) or `alterClazz` (existing bean of that class, else `newInstance()`); otherwise `mi.proceed()`.
- `FeatureAutoProxy.java`: `@Component("ff.autoproxy")`, extends `AbstractAutoProxyCreator`. Proxies a bean only if one of its interfaces (not `java.*`) has `@Flip` on the type or on a declared method; caches results per interface.
- `package-info.java`: package docs.

## Gotchas
- If the feature is off and neither `alterBean` nor `alterClazz` is set, the advisor returns `null` without calling the real method. If the feature is on and no alternative is set, the original method runs.
- Scanning is interface-based: `@Flip` on a class only (no annotated interface) is not picked up by `FeatureAutoProxy`.
- Static methods are rejected (`IllegalArgumentException`).
- `getExecutedBeanName` needs `@Component`/`@Service`/`@Repository` on the class, or falls back to scanning all beans (XML-declared).
- `InvocationTargetException` is unwrapped unless `DragonRider.isAlterBeanThrowInvocationTargetException()`.
