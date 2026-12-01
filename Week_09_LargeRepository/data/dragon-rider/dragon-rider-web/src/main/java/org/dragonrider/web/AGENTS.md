# org.dragonrider.web

Entry-point servlets of the Thymeleaf console.

## Files
- `DragonRiderServlet`: base `HttpServlet`. `init` loads the `RuneProvider` class named by init-param `runeprovider` (calls its static `getInstance()`), stores the `DragonRider` in the ServletContext attribute `DRAGONRIDER`, optionally stores init-param `customCSS`, builds the Thymeleaf `TemplateEngine` (ClassLoaderTemplateResolver, prefix `views/view-`, suffix `.html`, 1h cache, `CustomMessageResolver`) and registers the controllers. Controllers sit in a static map keyed by view name.
- `DragonRiderDispatcherServlet`: the concrete servlet. Routes on the first path segment: `static` -> `StaticResourceController`, `api` -> `OperationsController` (JSON), other known view names -> that controller (GET/POST), default view `home`. Unknown view on GET sets `targetView` to 404 but does not render it (the local variable is just reassigned); unknown POST likewise does nothing.
- `package-info.java`: javadoc only.

## Subfolders
- `bean`: constants and small view beans.
- `console`: message resolver copy and image-to-base64 helper.
- `controller`: one controller per view plus the JSON API and static file server.
- `embedded`: legacy single-servlet console (`HeraldServlet`).
- `taglib`: JSP tags `enable`/`disable`.
- `thymeleaf`: dialect and attribute processors (mostly stubs).
- `utils`: classpath file loading, cookie/session helpers.
