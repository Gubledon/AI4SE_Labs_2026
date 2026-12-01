# org.dragonrider.heraldhall

The command shell: read loop, command dispatch, option definitions and terminal rendering.

## Important files
- `MainHeraldHall.java`: entry point. Shows the banner, builds `DragonRiderHeraldHallProcessor("dragonrider-heraldhall-config.xml")`, then loops forever: prompt, read a line from stdin, `evaluate`. The loop ends only through the `exit` command (`System.exit(0)`). Has TODOs for a `-conf` option and non-interactive mode.
- `DragonRiderHeraldHallProcessor.java`: holds the `envs` map (`Map<String, DragonRider>`, loaded as all `DragonRider` beans of the Spring context), optional `AUTHORIZED_USERS` map (user -> password; if empty, no credentials are needed) and the current environment. `evaluate()` dispatches to not-connected commands (`help`/`?`, `list`/`ls`, `connect`, `exit`/`quit`) or connected commands (`conf`, `features`, `properties`, `enable`/`disable -f`, `enableGroup`/`disableGroup -g`, `addToGroup`/`removeFromGroup -f -g`, `grant`/`revoke -r -f`, `enableAudit`/`disableAudit`, `update -p -v`, `quit` to disconnect, `exit`). Works through `getRelicVault()` and `getPropertiesStore()` of `DragonRider`.
- `DragonRiderHeraldHallOptions.java`: static factories of commons-cli `Options` for each command (`connectOptions`, `enableFeatureOptions`, `enableGroupOptions`, `grantOptions`, `addGroupOptions`, `propertyOptions`).
- `DragonRiderHeraldHallDisplay.java`: static rendering: banner, prompt, help texts, tables of environments, features, properties, and `conf`. Maps property type class names to short names (`Integer`, `Boolean`, ...).
- `package-info.java`: package javadoc.

## Gotchas
- The Spring config file name is hard-coded in `MainHeraldHall` and in the tests.
- `parseSpringContext` closes the Spring context right after loading, and only logs an error if it fails (the envs map stays empty).
- `commons-cli` classes appear as `org.apache.commons.heraldhall.*` in imports (renamed).
- The `displayEnvironments` property count checks `fs != null` but uses `ps`.

## Subfolders
- `ansi/`: ANSI color and attribute helpers.
- `util/`: OS detection.
