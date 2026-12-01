# audit

Audit and monitoring of feature and property usage. Events are built by the audit proxies and by `DragonRider.check`, pushed asynchronously through `EventPublisher`, and saved in an `EventRepository`.

## Files
- `Event`: audit record (uuid, timestamp, type, name, action, hostName, source, duration, user, value, customKeys). Comparable, serializable.
- `EventBuilder`: fluent builder. `new EventBuilder(dragonRider)` fills source and current user from the `AuthorizationsManager`. Methods: `feature`, `group`, `property`, `action`, `duration`, `type`, `value`, `build`.
- `EventConstants`: action names (`checkOn`, `checkOff`, `toggle-on`, `create`, `update`, `create-schema`...), target types (`feature`, `group`, `property`, `relicvault`, `propertyStore`), sources (`JAVA_API`, `EMBEDDED_SERVLET`, `WEB_API`, `SSH`), attribute names.
- `EventPublisher`: thread pool (default queue 100, 4 threads) running `EventWorker`s. `publish()` waits up to 2000 ms for the save and swallows all exceptions (audit must not break business code). `stop()` only shuts down an executor it created.
- `EventWorker`: Callable that saves one event to the repository.
- `EventRejectedExecutionHandler`: on a full queue, waits 1 s and retries once.
- `PublisherThreadFactory`: names/creates the publisher threads.
- `EventQueryDefinition`: query parameters (time window, filters) for repository queries.
- `EventSeries`: sorted set of events (`TreeSet<Event>`), has a capacity constructor.
- `MutableHitCount`: counter used for hit statistics.

## Subfolders
- `chart/`: chart data beans (pie, bar, time series).
- `proxy/`: decorators of the stores that publish events.
- `repository/`: `EventRepository` interface and implementations.

## Gotchas
- Because `publish` blocks up to the timeout, enabling audit adds latency to every `check`.
