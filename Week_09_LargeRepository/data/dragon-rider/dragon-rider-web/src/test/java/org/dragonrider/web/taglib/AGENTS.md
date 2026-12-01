# taglib (tests)

- `FeatureTagEnableTest`: JUnit 4 + Mockito spy + Spring `MockPageContext`. Creates a `DragonRider` with feature `my-awesome-feature` enabled, puts it in the page context under `DRAGONRIDER`, and checks `FeatureTagEnable.doStartTag()` returns `EVAL_BODY_INCLUDE`. Two cases: normal (reuses the current `ToggleContext`) and `shareHttpSession=true` (a new context with `LOCALE` = "localhost" is used).
- No test exists for `FeatureTagDisable`, controllers or servlets.
