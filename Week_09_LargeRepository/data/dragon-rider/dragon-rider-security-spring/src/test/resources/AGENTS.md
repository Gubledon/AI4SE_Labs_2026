# src/test/resources

Test config for `dragon-rider-security-spring`.

## Files
- `test-dragon-rider-security-spring.xml`: feature definitions. `first` (enabled, needs role `ROLE_USER`) and `third` (enabled, needs roles `X` and `Y`).
- `applicationContext-dragon-rider-security.xml`: Spring beans: a `DragonRider` bean with an `InMemoryRelicVault` store and a `SpringSecurityAuthorisationManager`.
- `logback.xml`: console appender, root and `org.springframework` at WARN.

## Gotchas
- The bean class names in the context XML are written with hyphens (`org.dragon-rider.DragonRider`), which are not valid Java package names. Likely a rename artefact.
