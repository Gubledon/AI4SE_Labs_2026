# org.dragonrider.citadelwatch

Package with the JMX (Spring `@ManagedResource`) beans that publish DragonRider.

## Important files
- `DRAGONRIDERMBean.java`: the working MBean, `@Component`, ObjectName `org.dragonrider.citadelwatch:type=DRAGONRIDER`. It `@Autowired`s a `org.dragonrider.DragonRider`. Attribute `FeaturesStatus` (Map featureId -> enabled, built from `getFeatures()`). Operations: `enableFeature`, `disableFeature`, `getPermissions(featureId)`, `grantRoleOnFeature(authRole, featureId)`, `removeAuthRoleFromFeature(authRole, featureId)`. Role operations go through `getRelicVault()`. Has `get/setDragonRider`.
- `RelicVaultMBeanSpring.java`: `@Component` MBean (`type=RelicVaultMBeanSpring`) implementing `org.dragonrider.core.RelicVault`. Incomplete: the `internalStore` field has its `@Autowired` commented out (it stays null), only enable/disable/exist/create/read delegate to it, and the other methods are TODO stubs returning null/false/nothing.
- `RelicVaultMBean.java`: empty class.
- `package-info.java`: package javadoc.

## Gotchas
- Because `RelicVaultMBeanSpring` is a `@Component` in the scanned package with a null store, using it would throw NullPointerException.
- Connects to dragon-rider-core (`DragonRider`, `Feature`, `RelicVault`); needs a `DragonRider` bean in the Spring context.

## Subfolders
- `client/`: empty client stubs.
