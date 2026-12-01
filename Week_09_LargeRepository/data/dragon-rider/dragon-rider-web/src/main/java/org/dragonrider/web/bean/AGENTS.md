# bean

Constants and small view beans for the Thymeleaf console.

## Files
- `WebConstants`: all string constants. View names (`home`, `404`, `static`, `api`, `featureUsage`, `timeSeries`, `audit`), operation names (`enable`, `disable`, `update`, `delete`, `createProperty`, `toggleGroup`, ...), request params (`uid`, `op`, `ope`, `lang`, `sd`/`ed` date range), role names (`DRAGONRIDER_CONSOLE_READ/WRITE/ADMIN`), servlet init-param names (`runeprovider`, `customCSS`), session attribute `DRAGONRIDER`, cookie/session key `dragonrider_console_language`.
- `HomeBean`: serializable bean for the home page (uptime, class names of feature store, property store, security, monitoring and cache, counts of features/properties/groups/events; defaults to the `disabled` picture name).
- `Interval`: plain start/end time pair.

## Gotchas
- `WebConstants` also defines `RESOURCE_*_FILE` and `TEMPLATE_FILE*` with `.dat` names; these are not used by the legacy renderer, which uses `embedded/ConsoleConstants` instead.
