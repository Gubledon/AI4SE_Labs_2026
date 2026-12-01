# src/main

Production sources of the web console.

## Subfolders
- `java`: servlets, controllers, JSP tags, Thymeleaf dialect, utils.
- `resources`: views, static assets, message bundles, tld, legacy embedded template/css/js, sample `dragon-rider.xml`, `jetty.xml`.

There is no `webapp`/`WEB-INF` folder: the module is a jar, and the host application declares the servlet in its own web.xml.
