# org/dragonrider/runeward/test/noalterbean

`@Flip` without `alterBean`/`alterClazz`: feature off means the call is skipped.

## Files
- `SampleService.java`: interface with `@Flip(name = "AwesomeFeature")`.
- `SampleServiceFeature.java`: `@Component("dragonrider.runeward.noalterbean")` implementation.
- `SampleServiceFeatureTest.java`: Spring runner test on `applicationContext-dragonrider-runeward-test.xml`.
