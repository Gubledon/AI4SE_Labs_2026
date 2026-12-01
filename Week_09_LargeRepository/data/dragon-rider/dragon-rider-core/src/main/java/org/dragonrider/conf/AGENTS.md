# conf

XML configuration loading and export.

## Files
- `XmlParser` (final): `parseConfigurationFile(InputStream)` returns an `XmlConfig`. Handles `<features>` (with `<feature uid enable description>` and `<feature-group name>`), `<flipstrategy class>` with `<param name value>`, `<security><role name/>`, `<properties>` and `<custom-properties>`. Also `exportFeatures(map)` / property export to an XML `InputStream` (UTF-8).
- `XmlConfig`: result bean with `LinkedHashMap`s of `Feature` and `Property<?>`.
- `XmlParserErrorHandler`: SAX error handler for the parser.

## Gotchas
- `getDocumentBuilder()` is a lazily created static, shared `DocumentBuilder` (not thread-safe by JDK contract). It disables DOCTYPE and external entities (XXE protection) and does not validate against the XSDs in `src/main/resources`.
- `features` and `properties` tags must each appear at most once; any parse error is rethrown as `IllegalArgumentException`.
- Used by `AbstractRelicVault.importFeaturesFromXmlFile`, the in-memory stores and `DragonRider.parseXmlConfig`.
