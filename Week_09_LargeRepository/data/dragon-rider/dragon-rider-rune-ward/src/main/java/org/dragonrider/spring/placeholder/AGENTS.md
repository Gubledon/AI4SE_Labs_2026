# org/dragonrider/spring/placeholder

Replaces placeholders in Spring bean definitions with values from dragon-rider.

## Files
- `DragonRiderPropertiesPlaceHolderConfigurer.java`: `BeanFactoryPostProcessor` (`Ordered`). Visits every bean definition except itself with a `PropertiesPlaceHolderBeanDefinitionVisitor`; wraps failures in `BeanInitializationException`. Needs a `dragonrider` property.
- `PropertiesPlaceHolderBeanDefinitionVisitor.java`: extends `BeanDefinitionVisitor`. Resolves `@dragonriderProperty{name}` (property's `asString()`, recursive) and `@dragonriderFeature{name}` (`"true"`/`"false"` from `isEnable()`). Unknown names throw `PropertyNotFoundException` / `FeatureNotFoundException`; circular references throw `BeanDefinitionStoreException`. Reads `dragonrider.getProperties()` and `getFeatures()`.
- `package-info.java`: package docs.

## Gotchas
- In the feature loop, the replacement end index is computed with `PLACEHOLDER_FEATURE_PREFIX.length()` instead of the suffix length, unlike the property loop. Looks like a bug; not tested by me.
- The visitor throws `IllegalArgumentException` if the `DragonRider` is null.
