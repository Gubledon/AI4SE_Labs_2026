# resources/domain

POJO "ApiBeans" used as request/response bodies, annotated with Jackson (`@JsonProperty`, `@JsonInclude`) and Swagger (`@ApiModel`). They convert from core objects via constructors; some convert back.

## Files
- `FeatureApiBean`: feature (uid, enable, description, group, permissions, `toggledoctrine`, `customProperties` map). Built from `Feature`. JSON key is `toggledoctrine` (lower case).
- `PropertyApiBean`: property (name, description, type, value as string, fixedValues). `asProperty()` rebuilds a property via `PropertyFactory.createProperty`.
- `ToggleDoctrineApiBean`: flipping strategy (type class name, `initParams` map).
- `RelicVaultApiBean`: feature store status (type, numberOfFeatures, numberOfGroups, features, groups, cache).
- `PropertyStoreApiBean`: property store status (type, numberOfProperties, properties, cache).
- `CacheApiBean`: cache provider/store and cached feature and property names.
- `DragonRiderStatusApiBean`: root status (uptime string built manually from `getStartTime`, autocreate, version, featuresStore, eventRepository, authorizationsManager; null parts omitted).
- `AuthorizationsManagerApiBean`: security manager class name and all permissions.
- `GroupApiBean` (group with full features) and `GroupDescApiBean` (group name + feature uids; used by `/groups`).
- `EventRepositoryApiBean`, `FeatureMonitoringApiBean`: monitoring data (hit count, pie chart, bar chart).
- `PieChartApiBean`, `PieSectorApiBean`, `BarChartApiBean`, `BarSeriesApiBean`: chart structures (label, color default "FFFFFF", value).
- `package-info.java`: "POJO used in REST interfaces (ApiBeans)".

## Notes
- `FeatureMonitoringApiBean` only sets `featureName` in its constructor; `eventsPie` and `barChart` stay null unless set.
- `PropertyStoreApiBean` has `@ApiModel` value "fpropertyStoreApiBean" (typo kept; affects the Swagger model name).
