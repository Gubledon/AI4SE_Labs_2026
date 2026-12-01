# src/main/resources

Classpath resources for the console.

## Files
- `dragon-rider-messages.properties` plus `_de`, `_en`, `_es`, `_fr`, `_ja`, `_pt_BR`: i18n bundles for the Thymeleaf views.
- `dragon-rider-template.html`, `dragon-rider-monitoring.html`: page templates of the legacy embedded console (`{SERVLET_CONTEXT}`, `{ALERT}`, `{FEATURE_ROWS}` placeholders replaced by `ConsoleRenderer`).
- `dragon-rider-embedded.css`, `dragon-rider-embedded.js`: styles/scripts served by the legacy console via `?rsc=css|js`.
- `dragon-rider.xml`: sample feature/property configuration (features with groups, roles, custom properties, an expression strategy; plain properties a-g). Same format that `XmlParser` imports/exports.
- `jetty.xml`: Jetty `HttpConfiguration` snippet (port 8080 default, secure port 8443).

## Subfolders
- `META-INF/tags`: JSP tag library descriptor.
- `static`: vendored css/js/fonts/images served by `StaticResourceController`.
- `views`: Thymeleaf templates (`view-*.html`).

## Gotchas
- File names use `dragon-rider-` (hyphen) while the Java constants ask for `dragonrider-` (no hyphen); see `console` and `embedded` notes.
- The sample XML refers to `org.dragon-rider.*` class names (hyphenated), which are not valid Java packages.
