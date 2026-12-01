# web

Configuration beans and constants shared with the web API and embedded console (implemented in other modules). No servlet or REST code in this package, so core stays free of web dependencies.

- `RuneProvider`: interface with `getDragonRider()`, the way the console obtains the `DragonRider` instance.
- `ApiConfig` (implements `RuneProvider`): settings bean for the REST API. Flags `authenticate`, `autorize`, `log`, `documentation` (default true), users (login to password), `apiKeys`, permissions per user/key, `host` (default `localhost`), `port` (default 8282), `webContext` (default `dragonrider-demo`), version from the jar manifest.
- `ApiConfigBuilder`: builder for `ApiConfig`.
- `DragonRiderWebConstants`: REST path and operation names (`features`, `properties`, `groups`, `store`, `propertyStore`, `monitoring`, `security`, `cache`; operations `enable`, `disable`, `check`, `grantrole`, `removerole`, `addGroup`, `removeGroup`, `update`, `createSchema`, `clear`) and the `Location` header / `PARAM_` prefix for custom strategy params.
