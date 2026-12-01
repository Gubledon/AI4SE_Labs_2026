# source

Direction DragonRider -> Spring: makes the DragonRider property store visible as a Spring Cloud bootstrap property source.

## Files
- `DragonRiderBootstrapConfiguration`: `@Configuration` with a nested config, enabled unless `spring.cloud.custom.config.enabled=false`. Takes the `DragonRider` bean in its constructor (and prints it with `System.out.println`) and declares the `DragonRiderPropertySourceLocator` bean.
- `DragonRiderPropertySourceLocator`: implements Spring Cloud `PropertySourceLocator`; `locate()` returns a new `DragonRiderPropertySource`.
- `DragonRiderPropertySource`: extends `EnumerablePropertySource`, name `DRAGONRIDERSource`. `getPropertyNames()` uses `dragonrider.getPropertiesStore().listPropertyNames()`; `getProperty(name)` returns the `Property` object (not its raw value) or null if missing.
- `package-info.java`: package javadoc only.

## Core connection
Uses `org.dragonrider.DragonRider#getPropertiesStore()` and `org.dragonrider.property.Property`.

## Gotchas
- `getProperty` returns the `Property<?>` wrapper rather than a plain value.
- Registered through `src/main/resources/META-INF/spring.factories`, whose class name is wrong (see module AGENTS.md).
