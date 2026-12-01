# security

Hook for plugging an external security provider (Spring Security, Shiro...). DragonRider does not manage users or roles itself.

- `AuthorizationsManager`: interface. `getCurrentUserName()` (used for audit), `getCurrentUserPermissions()` (compared with `Feature.getPermissions()` in `DragonRider.isAllowed`), `listAllPermissions()`, `toJson()`.
- `AbstractAuthorizationManager`: implements `toJson()` (type class name plus all permissions) and `toString()`.

Implementations live in other modules. If no manager is set on `DragonRider`, every feature is allowed.
