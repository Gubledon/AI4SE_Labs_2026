# org.dragonrider.citadelwatch (tests)

## Important files
- `DRAGONRIDERMBeanTest.java`: Spring JUnit4 test that starts a JMX connector server on the platform MBean server, then reads `FeaturesStatus` and invokes `enableFeature`, `disableFeature`, `getPermissions`, `grantRoleOnFeature`, `removeAuthRoleFromFeature` on `org.dragonrider.citadelwatch:type=DRAGONRIDER`. Uses `AssertDragonRider` from `dragon-rider-test`.
- `SampleCITADELWATCH.java`: a class with an empty `main`; everything is commented-out sample code.

## Gotchas
- The test's `@ContextConfiguration` points at `classpath:applicationContext-dragonrider-citadelwatch-test.xml` and uses feature ids like `citadelwatchEnabledFeature`, but the files in `src/test/resources` are named `applicationContext-dragon-rider-citadel-watch-test.xml` and declare `citadel-watchEnabledFeature` etc. Names look mangled by the renaming, so this test probably cannot run as is. I did not run it.
- Its assertions on status look inverted (enabled feature asserted false). Not verified against core.
- `should_add_auth_role_to_feature` and `should_remove_auth_role_from_feature` are not `@Test` themselves, they are called from `should_get_feature_auth_roles`.

## Subfolders
- `client/`: tests for the client stubs.
