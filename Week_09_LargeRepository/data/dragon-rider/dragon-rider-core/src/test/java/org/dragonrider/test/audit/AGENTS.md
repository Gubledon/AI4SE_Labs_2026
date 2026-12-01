# test/audit

Tests for auditing: event repositories, event worker, audit bean, and the audit proxies around stores.

## Key files
- `AbstractEventRepositoryTest`: base for event repository tests; loads features with `new InMemoryRelicVault("dragonrider.xml")`.
- `InMemoryEventRepositoryTest`, `SettlementLedgerTest`: concrete subclasses (in-memory and JDBC repository). `SettlementLedgerTest` builds an embedded DB from `classpath:schema-ddl.sql` + `ff-store.sql`.
- `SettlementLedgerSchemaTest` / `SettlementLedgerWithSchema`: JDBC repository with a named schema, using `named-schema-ddl.sql` and `schemanamed-ff-store.sql`. (`SettlementLedgerWithSchema` has no `Test` suffix and is a plain class.)
- `RelicVaultAuditProxyTest`: extends `store/CoreRelicVaultTestSupport`.
- `PropertyStoreAuditProxyTest`: extends `property/AbstractPropertyStoreJunitTest`.
- `AuditBeanTest`, `EventWorkerTest`: standalone unit tests (EventWorkerTest uses mocks).

## Gotchas
- Fixture name `dragonrider.xml` vs resource file `dragon-rider.xml` (see `../../../../resources/AGENTS.md`).
