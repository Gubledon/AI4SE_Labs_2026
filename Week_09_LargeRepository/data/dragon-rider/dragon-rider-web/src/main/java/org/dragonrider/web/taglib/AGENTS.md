# taglib

JSP tags to show or hide page content depending on a feature's state.

## Files
- `AbstractFeatureTag`: `TagSupport` base. Finds the `DragonRider` via `pageContext.findAttribute("DRAGONRIDER")` in any scope, prints a red error if missing or if the feature does not exist (and autocreate is off), otherwise evaluates. Attributes: `featureid`, `shareHttpSession`, `var`, `scope` (exports the boolean result). With `shareHttpSession` a fresh `ToggleContext` carrying the request's local name (`LOCALE`) is used.
- `FeatureTagEnable`: body shown when `dragonrider.check(featureId, ctx)` is true.
- `FeatureTagDisable`: body shown when the check is false.
- `package-info.java`: javadoc only.

## Gotchas
- `META-INF/tags/dragon-rider.tld` references `org.dragon-rider.web.taglib.*` (hyphen), which is not a valid Java package; the real package is `org.dragonrider.web.taglib`.
- Tested by `src/test/.../taglib/FeatureTagEnableTest`.
