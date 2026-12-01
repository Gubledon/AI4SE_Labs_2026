# dragon-rider (repository root)

A set of Maven modules (Java, `.java-version` = 1.8.0.162) for a feature-toggle and property-store library. There is no root `pom.xml` here: each module has its own, and `dragon-rider-core` names an external parent `dragon-rider-parent` 1.8.3 that is not in this repo. Every folder below has its own `AGENTS.md`; read the one closest to the code you touch.

## Naming (read this first)
Class names were renamed, so use these roles:
- `DragonRider` is the main facade (`dragon-rider-core`).
- `RelicVault` is the feature store; `EstateScroll` is the string property store; `PropertyStore` holds typed properties.
- `ToggleDoctrine` is a toggle strategy; `ToggleContext` is the per-call context.
- `SettlementLedger` is the JDBC event repository; `RelicLedger` is the JDBC feature store.
- The rename was done by text replacement and left breakage in many modules: resource names (`dragon-rider-*.xml`) differ from what code and tests load (`dragonrider-*.xml`), and some XML/TLD/DRL files contain invalid hyphenated class names such as `org.dragon-rider...`. Each module's `AGENTS.md` lists the cases found. Do not assume tests run as written.

## Modules
| Module | Role |
|---|---|
| `dragon-rider-core` | Core API: `DragonRider` facade, stores (in-memory, JDBC, key/value), strategies, audit, cache, XML config, XSDs and SQL DDL. No compile dependencies. |
| `dragon-rider-test` | Shared test-support jar: abstract JUnit bases for feature stores, property stores, caches and event repositories. Used with `test` scope by store modules. |
| `dragon-rider-utils-json` | Jackson parsers and `JsonString*Mapper` classes, used by stores that keep JSON text. |
| `dragon-rider-rune-ward` | Spring integration: `@Flip` auto-proxy, field injection annotations, XML namespace, placeholders. |
| `dragon-rider-security-spring` | `SpringSecurityAuthorisationManager`: roles from Spring Security's `SecurityContextHolder`. |
| `dragon-rider-web` | Web admin console (servlet + Thymeleaf controllers, static assets, JSON API under `/api`). |
| `dragon-rider-webapi` | JAX-RS REST resources under `/dragonrider`, DTOs, Swagger config. |
| `dragon-rider-webapi-gryphon-codex` | Jersey 2 binding for the web API, auth filters, plus HTTP client stores (`RelicVaultHttp`, `PropertyStoreHttp`). |
| `dragon-rider-citadel-watch` | JMX MBean for `DragonRider`. Only `DRAGONRIDERMBean` works; the rest are stubs. |
| `dragon-rider-herald-hall` | Interactive command-line shell (`MainHeraldHall`). Depends on rune-ward and store-rune-coffer. |
| `dragon-rider-strategy-oracle-brew` | Optional strategy that asks a Drools/KIE rule engine. |
| `dragon-rider-store-*` | Persistence backends, below. |

### Store modules (all implement core store classes)
- `council-seal`: Consul key/value. `dragon-hoard`: CouchDB. `goblin-vault`: HBase. `knot-weaver`: Neo4j.
- `phoenix-nest`: Redis (Jedis). `raven-roost`: Ehcache 2. `shaman-scroll-v3`: MongoDB. `sorceress-chronicle`: Cassandra.
- `titan-vault`: Couchbase. `wyvern-spring`: Elasticsearch 1.7 (the connection constructor deletes and recreates the index). `willow-ledger`: SQL via Spring JDBC (HSQLDB in tests).
- `titan-hold-phoenix-vault`: AWS DynamoDB. `titan-hold-griffin-seal`: AWS SSM Parameter Store (properties only).
- `rune-coffer`: generic JSR-107 JCache layer. `storm-forge` (Hazelcast) and `ember-forge` (Ignite) build on it.
- `guild-charter`: bridge to Apache Commons Configuration. `ember-ledger` (Netflix Archaius) builds on it.
- `spring-sky-charter`: Spring Cloud Config property source, read-only, no database.
- Many store tests are `@Ignore`d or need a running server.

## Dependency picture
`dragon-rider-core` is at the bottom. Stores, `utils-json`, `rune-ward`, `security-spring`, `citadel-watch` and the web modules all depend on it. `storm-forge` and `ember-forge` depend on `rune-coffer`, `ember-ledger` on `guild-charter`, `herald-hall` on `rune-ward` and `rune-coffer`, JSON-text stores on `utils-json`, `webapi-gryphon-codex` on `webapi`.

## Where to look
- Core API and strategies: `dragon-rider-core/src/main/java/org/dragonrider/` (`DragonRider.java`, `core/`, `strategy/`).
- Feature and property stores: `core/` (interfaces), `store/` and `property/store/` in core, then a `dragon-rider-store-*` module.
- Audit and charts: `audit/` in core. Cache: `cache/` in core.
- XML config and schemas: `conf/` and `src/main/resources/*.xsd` in core.
- Web console: `dragon-rider-web`. REST API: `dragon-rider-webapi`, wired by `dragon-rider-webapi-gryphon-codex`.
- Spring integration: `dragon-rider-rune-ward` (annotations, proxies), `dragon-rider-security-spring` (auth).
- Tests: `dragon-rider-core/src/test` (contract suite `CoreRelicVaultTestSupport`, `AbstractDragonRiderTest`) and `dragon-rider-test` (reusable bases for store modules).
