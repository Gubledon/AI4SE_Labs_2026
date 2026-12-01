# strategy

Built-in `ToggleDoctrine` (flipping strategy) implementations. A strategy runs only after the feature is enabled and permitted (see `DragonRider.check`).

## Files
- `RevolvingDoctrine` (abstract): base class. Holds `initParams` (`Map<String,String>`), `getType()` (class name), `assertRequiredParameter(name)`, `toJson()`. Subclasses read their parameters in `init(featureName, params)`.
- `PonderationStrategy`: param `weight` (0..1). `evaluate` is `Math.random() <= weight`, i.e. random percentage rollout, no stickiness per user.
- `DarkLaunchStrategy`: subclass of `PonderationStrategy` (same behaviour, different name/intent).
- `ClientFilterStrategy`: param `grantedClients` (comma list). Reads `clientHostName` from the `ToggleContext` (`HERALDHALLENT_HOSTNAME`).
- `WhiteListStrategy`: subclass of `ClientFilterStrategy` (allow listed clients).
- `BlackListStrategy`: subclass of `ClientFilterStrategy`; `evaluate` returns the negation.
- `ServerFilterStrategy`: param `grantedServers` (comma list). Uses `serverHostName` from the context, or `IOUtil.resolveHostName()` when absent.

## Subfolders
- `el/`: boolean expression strategy over other features.
- `time/`: release-date and office-hours strategies.

## Gotchas
- Strategies are created by reflection from the class name plus params (`utils/MappingUtil.instanceToggleDoctrine`), so they need a public no-arg constructor and a working `init`. Persisted form is class name plus `key=value` params string.
- `ServerFilterStrategy.init` splits the list without trimming (the String constructor trims).
