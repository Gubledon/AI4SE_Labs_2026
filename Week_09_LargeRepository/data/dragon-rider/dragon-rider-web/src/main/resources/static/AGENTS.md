# static

Static assets of the Thymeleaf console, served by `StaticResourceController` at `<servlet>/static/{css|js|font|img}/<file>`. Views reference them with `th:href="@{static/...}"`. Mostly vendored third-party files.

## Subfolders
- `css`: Bootstrap 2, Font Awesome 3.2.1, DataTables, datetimepicker, plus own `style.css`, `dashboard.css`.
- `font`: Font Awesome font files.
- `img`: logos, backgrounds, icons, flags, datastore logos.
- `js`: jQuery, Bootstrap, jqPlot, DataTables, datetimepicker, plus own scripts.

## Gotcha
- The controller caches by file name only and uses only the last path segment, so nested folders like `js/jqplot/plugins` or `img/db` are not addressed by their subpath in the cache key.
