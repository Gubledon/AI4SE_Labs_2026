# audit/proxy

Decorators that wrap a store, time each call with `System.nanoTime()` and publish an `Event` through the `DragonRider` event publisher.

- `RelicVaultAuditProxy`: wraps a `RelicVault`. Publishes `toggle-on`, `toggle-off`, `create`, `update`, `delete`, `create-schema`, and ad-hoc actions `GRANT ROLE x` / `REMOVE ROLE x`; group operations are published with the group target.
- `PropertyStoreAuditProxy`: same for a `PropertyStore`.

Both expose `getTarget()`. `DragonRider.init()` installs or removes them depending on `enableAudit`, and `getConcreteRelicVault()` unwraps them. Constructed as `new RelicVaultAuditProxy(dragonRider, target)`.
