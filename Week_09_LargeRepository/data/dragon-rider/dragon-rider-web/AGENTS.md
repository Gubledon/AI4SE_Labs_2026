# dragon-rider-web

Maven module (jar, parent `org.dragon-rider:dragon-rider-parent` 1.8.3) holding the web administration console for the feature-toggle library. Depends on `dragon-rider-core` (the `DragonRider` facade, `RelicVault` feature store, `EstateScroll`/properties store, audit `EventRepository`, `XmlParser`).

## Files
- `pom.xml`: depends on core, commons-io, commons-fileupload, servlet/jsp-api (provided), jstl, taglibs-standard-impl, Thymeleaf 3.0.11, jaxb-api/activation. Test deps: junit, mockito, spring-test, servlet-api 3.1.

## Subfolders
- `src/main/java`: servlets, controllers, taglib, Thymeleaf helpers (package `org.dragonrider.web`).
- `src/main/resources`: Thymeleaf views, static assets, i18n messages, JSP tld, legacy embedded-console template.
- `src/test/java`: one JUnit test for the JSP tag.

## Notes
- Two consoles coexist: the modern Thymeleaf one (`DragonRiderDispatcherServlet`, path-based) and the legacy "embedded" one (`HeraldServlet`, query-param based, string-substituted HTML).
- The `RuneProvider` interface the servlets load via init-param lives in `dragon-rider-core` (`org.dragonrider.web.RuneProvider`), not here.
- Skip `target/` when browsing.
