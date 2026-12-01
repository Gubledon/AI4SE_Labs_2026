# views

Thymeleaf templates, resolved as `views/view-<name>.html` by the `ClassLoaderTemplateResolver` in `DragonRiderServlet` (HTML mode, 1h cache). `<name>` equals the controller's view name.

## Page templates (one per controller)
- `view-home.html`, `view-infos.html`, `view-features.html`, `view-properties.html`, `view-settings.html`, `view-audit.html`, `view-featureUsage.html`, `view-timeSeries.html`, `view-404.html`.

## Shared fragments
- `view-header.html`: `<head>` fragment (`th:fragment="head"`): meta tags, Bootstrap/Font Awesome/style/dashboard css and jQuery/Bootstrap/base.js via `@{static/...}` links.
- `view-navbar.html`: top navigation.
- `view-messages.html`: alert box for `msgType`/`msgInfo`.
- `view-modal-home.html`, `view-modal-features.html`, `view-modal-properties.html`: modal dialogs per page.

## Variables
Set by controllers: `uptime`, `version`, `secure`, `userName`, `userPermissions`, `TITLE`, `msgType`, `msgInfo`, and page-specific data (`homebean`, `listOfFeatures`, `listOfProperties`, `groupList`, `from`/`to`, `auditTrail`...). Text comes from the message bundles via the custom resolver.
