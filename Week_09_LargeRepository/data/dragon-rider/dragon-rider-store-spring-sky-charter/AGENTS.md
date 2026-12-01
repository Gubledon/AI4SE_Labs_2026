# dragon-rider-store-spring-sky-charter

Spring Cloud integration module. It exposes DragonRider properties as a Spring Cloud bootstrap property source, and has a property store backed by a Spring `PropertySource`. Maven jar, parent `dragon-rider-parent` 1.6.6-SNAPSHOT.

## Technology
Spring Cloud Config (`spring-cloud-config-server` 1.4.6, property `spring.sky-charter.version`) and the Spring Boot starter. No database.

## Files
- `pom.xml`: depends on `dragon-rider-spring-boot-starter`, `dragon-rider-utils-json`, `spring-cloud-config-server`, `commons-logging`; test deps `dragon-rider-test`, junit, logback, spring-test. It does not declare `dragon-rider-core` directly (it comes in through the starter).
- `.springBeans`: Spring Tools Suite (Eclipse) project marker. XML descriptor with empty `configs`/`autoconfigs`/`configSets`. IDE metadata only, no runtime effect.

## Subfolders
- `src/`: sources and resources (there is no `src/test`).

## Entry points and core connection
- Bootstrap entry: `META-INF/spring.factories` registers `DragonRiderBootstrapConfiguration` under `org.springframework.cloud.bootstrap.BootstrapConfiguration`.
- Core classes used: `org.dragonrider.DragonRider`, `Property`, `AbstractPropertyStore`, `Util`. `DragonRiderPropertyStoreSpringConfig` extends `AbstractPropertyStore` (the EstateScroll property store base).

## Gotchas
- `spring.factories` names the class `org.dragon-rider.spring.sky-charter.source.DragonRiderBootstrapConfiguration`, which does not match the real package `org.dragonrider.spring.skycharter.source`. Likely a side effect of renaming, so auto-registration would not find the class.
- `DragonRiderEnvironmentRepository.findOne` is an unimplemented stub returning null.
- The Spring-config property store is read-only: create, delete and clear throw `UnsupportedOperationException`.
