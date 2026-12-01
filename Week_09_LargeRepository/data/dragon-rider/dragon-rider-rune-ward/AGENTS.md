# dragon-rider-rune-ward

Maven jar module (parent `dragon-rider-parent` 1.8.3). Spring integration for dragon-rider: the `@Flip` annotation (AOP feature toggling that routes calls to an alternative bean/class), field injection of features and properties, a custom XML namespace, and `@dragonriderProperty{..}` placeholders in bean definitions.

## Files
- `pom.xml`: depends on `dragon-rider-core` (`${project.version}`), `slf4j-api`, `spring-context`. Test scope: `spring-test`, `dragon-rider-test`, `spring-aspects`. Overrides `license.licenseResolver` to `../src/license`.
- `.gitignore`: ignore rules for the module.

## Subfolders
- `src/`: main and test sources.

## Connections and gotchas
- Core types come from `dragon-rider-core`: `DragonRider` (main facade), `ToggleContext`, `ToggleDoctrine` (strategy), `RelicVault` (feature store), `Property` and the property store (EstateScroll role).
- Tests configure Spring with XML contexts that use hyphenated class and package names (`org.dragon-rider...`) while code and `@ContextConfiguration` use `dragonrider` names. Rename artefacts, so some mismatches are visible. I did not check whether the tests pass.
- Nothing here depends on `dragon-rider-security-spring`.
