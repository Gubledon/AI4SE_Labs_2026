# org/dragonrider/runeward

Tests for `@Flip` and `FeatureAdvisor`, plus sample services in subpackages.

## Files
- `FeatureAdvisorTest.java`: Spring runner test using `applicationContext-dragonrider-runeward-test.xml`.
- `FeatureAdvisorBisTest.java`: a single `@Ignore`d test with an inner interface using `@Flip`; effectively empty.

## Subfolders
- `cglib/`: advisor test with CGLIB class proxies (AspectJ auto-proxy).
- `tag/`: tests for the XML tag and the autowire post-processor.
- `test/`: sample service hierarchies (greeting, goodbye, context, ...) and their tests.
