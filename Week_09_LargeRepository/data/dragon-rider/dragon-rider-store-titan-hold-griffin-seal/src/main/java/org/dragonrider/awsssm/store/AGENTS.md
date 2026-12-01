# store

## Files
- `PropertyStoreTitanHoldGRIFFINSEAL`: extends `AbstractPropertyStore`. Uses `AWSSimpleSystemsManagement` and a root `path` (must start with "/" and not end with "/", else `IllegalArgumentException`). Constructors: `(String path)` using `AWSSimpleSystemsManagementClientBuilder.defaultClient()`, and `(AWSSimpleSystemsManagement client, String path)` for custom credentials or proxy.

## Behaviour
- Parameter name is `path + "/" + propertyName`. Create and update both go through `putParameter` (type `String`, overwrite false/true, description from the property).
- `readProperty` returns `new EstateScroll(name, value)`; missing parameters become `PropertyNotFoundException`. `existProperty` is implemented by trying `readProperty`.
- `readAllProperties` and `listPropertyNames` use `getParametersByPath` with `recursive=false` and strip the `path/` prefix.
- `clear()` deletes all parameters under the path via `deleteParameters`.
- `loadFromXMLFile(fileName)` / `loadFromXMLFileStream(InputStream)` parse a DragonRider XML with core `XmlParser` and create each property. Missing file gives `IllegalArgumentException`.

## Gotchas
- `readAllProperties` builds `new EstateScroll(parameter.getValue())` without the name.
- `getParametersByPath` is not paginated, so only the first page is returned for large sets.
- `updateProperty(Property)` fails with `PropertyNotFoundException` if absent; fixed values are not persisted.
