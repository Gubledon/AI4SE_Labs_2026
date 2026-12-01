# org/dragonrider/spring/namespace

Custom Spring XML namespace for dragon-rider (`http://www.dragon-rider.org/schema/springns`).

## Files
- `DragonRiderNameSpaceHandler.java`: `NamespaceHandlerSupport`; registers a parser for the `dragonrider` tag and one for `property-placeholder`.
- `DragonRiderNameSpaceConstants.java`: tag names, attribute names (`id`, `autocreate`, `fileName`, `authManager`, `storeProperty`, `storeFeature`, `auditRepository`) and bean ids (`dragonrider.placeholderconfigurer`, `dragonrider.placeholder`).
- `DragonRiderBeanDefinitionParser.java`: builds a `DragonRider` bean. With `fileName`, sets an `InMemoryRelicVault` and `InMemoryPropertyStore` loaded from that file. With `authManager`, sets `authorizationsManager` as a bean reference. `autocreate` is only logged, not applied.
- `DRAGONRIDERPlaceHolderBeanDefinitionParser.java`: registers a `DragonRiderPropertiesPlaceHolderConfigurer` (order 2) referencing the bean named `dragonrider`.
- `package-info.java`: package docs.

## Gotchas
- The XSD (`src/main/resources/springns-tags-1.4.xsd`) declares the element as `dragon-rider`, while the constant `TAG_DRAGONRIDER` is `dragonrider`. Rename artefact; check before relying on it.
- Only the storeProperty/storeFeature/auditRepository attributes are declared, not read by the parser.
