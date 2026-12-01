# controller

One controller per console page, plus the JSON API and the static file server. All extend `AbstractController`.

## Files
- `AbstractController`: holds `DragonRider`, `TemplateEngine` and the view name. `get(req,res)` resolves the locale (request `lang` param -> session -> cookie, cookie lives 1 year), builds a Thymeleaf `WebContext` with `uptime`, `version`, and `secure`/`userName`/`userPermissions` when an `AuthorizationsManager` is set, calls the subclass `get(req,res,ctx)`, then renders the view. Exceptions are caught and shown as `msgType=error`/`msgInfo`. Also parses audit date ranges (`sd`/`ed` -> `EventQueryDefinition`).
- `HomeController` (view `home`), `InfosController` (`infos`), `FeaturesController` (`features`: enable/disable, permissions, properties of a feature, strategies list), `PropertiesController` (`properties`), `SettingsController` (`settings`, audit toggle), `AuditController` (`audit`), `FeatureUsageController` (`featureUsage`), `TimeSeriesController` (`timeSeries`), `NotFoundController` (`404`).
- `OperationsController`: GET-only JSON API under `/api/{features|properties|featureUsage|timeSeries|audit|export}[/id]`. Charts come from the core `EventRepository` (pie/bar/time series). Unknown operation -> HTTP 400. Its POST is empty.
- `StaticResourceController`: serves `/static/{css|js|font|img}/name` from the classpath with in-memory caches keyed by file name only (so same-named files in different subfolders collide, e.g. `img/db` vs `img/flags`).
- `AdminConsoleController`: unused interface (`process`, `getTemplateFile`); no implementers seen in this module.

## Connections
- Registered in `../DragonRiderServlet.init`; views are `src/main/resources/views/view-<name>.html`.
- Uses `embedded/ConsoleOperations.exportFile` for exports.
