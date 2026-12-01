# org/dragonrider/spring/autowire

Injects feature and property values from dragon-rider into Spring bean fields.

## Files
- `DRAGONRIDERFeature.java`: field/method/parameter annotation, `value` (feature name) and `required` (default true).
- `DRAGONRIDERProperty.java`: same shape for properties.
- `AutowiredDRAGONRIDERBeanPostProcessor.java`: `@Component("dragonrider.autowiringpostprocessor")` `BeanPostProcessor`. After initialization it walks all fields up the class hierarchy.
  - Features: field type `Feature`, `Boolean` or `boolean` (gets `isEnable()`); anything else throws `IllegalArgumentException`.
  - Properties: field type `Property`, the property's parameterized type, or the primitive for the matching wrapper.
  - Reads from `dragonrider.getRelicVault()` and `getPropertiesStore()`. Missing and `required=true` throws; otherwise logs a warning and skips.
- `package-info.java`: package docs.

## Gotchas
- The field name is used when the annotation value is empty, but `value()` has no default, so it must always be written in practice.
- Uses commons-logging, not slf4j.
