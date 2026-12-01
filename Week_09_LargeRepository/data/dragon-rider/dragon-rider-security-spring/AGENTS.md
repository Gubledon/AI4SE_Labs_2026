# dragon-rider-security-spring

Maven jar module (parent `dragon-rider-parent` 1.8.3). Plugs Spring Security into dragon-rider so a feature's role restrictions are checked against the current Spring `Authentication`.

## Files
- `pom.xml`: depends on `dragon-rider-core` (`${project.version}`), `spring-context`, `spring-security-core`, `spring-security-web`, `spring-security-config`. Test scope: junit, jcl-over-slf4j, logback-classic, spring-test. Overrides `license.licenseResolver` to `../src/license`.

## Subfolders
- `src/`: main and test sources.

## Connections and gotchas
- Only one production class: `SpringSecurityAuthorisationManager`, extending `AbstractAuthorizationManager` (an `AuthorizationsManager` implementation, both live in `dragon-rider-core`, package `org.dragonrider.security`).
- Same package name as the core classes (`org.dragonrider.security`), split across two jars.
- Nothing in this module depends on `dragon-rider-rune-ward`.
