# src/main/resources/META-INF

Spring namespace discovery files.

## Files
- `spring.handlers`: maps `http://www.dragon-rider.org/schema/springns` to `org.dragon-rider.spring.namespace.DragonRiderNameSpaceHandler`.
- `spring.schemas`: maps `.../springns/springns-tags-1.4.xsd` to the classpath `springns-tags-1.4.xsd`.

## Gotchas
- The handler class name is written with a hyphen (`org.dragon-rider...`), not a valid Java package; the real package is `org.dragonrider.spring.namespace`. Rename artefact.
