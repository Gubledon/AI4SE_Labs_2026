# embedded

Legacy "embedded" console: one servlet that builds the whole page by string substitution instead of Thymeleaf.

## Files
- `HeraldServlet`: `HttpServlet` that instantiates the `RuneProvider` (init-param from `ConsoleConstants.PROVIDER_PARAM_NAME`, via `newInstance()`), puts `DragonRider` in the ServletContext. GET: `?rsc=css|js` serves assets, `?view=monitoring` shows audit, `?op=...&uid=...` runs enable/disable/read/delete on a feature (`RelicVault`) or property (properties store), `op=export` downloads XML. POST: multipart XML import (`flipFile` field, must end in `xml`), or edit/create feature/property and group toggle.
- `ConsoleOperations`: static operations behind the servlet: create/update feature (strategy class instantiated by name, `;`-separated `k=v` params), create/update property (via `PropertyFactory`), `importFile`/`exportFile` using core `XmlParser`.
- `ConsoleRenderer`: builds HTML by loading `dragonrider-template.html` and replacing `{ALERT}`, `{FEATURE_ROWS}`, `{PROPERTIES_ROWS}`, group/permission lists with `replaceAll`; also message boxes and audit rows.
- `ConsoleConstants`: constants for this servlet (file names, op names, params).
- `package-info.java`: javadoc only.

## Gotchas
- Resource names in `ConsoleConstants` (`dragonrider-template.html`, `dragonrider-embedded.css/js`, `dragonrider-monitoring.html`) differ from the files in resources (`dragon-rider-*.html/css/js`, hyphenated).
- Feature/property names containing `$` break the `replaceAll` rendering (the renderer reports this).
- The template shows a banner telling users to upgrade to the new console servlet.
