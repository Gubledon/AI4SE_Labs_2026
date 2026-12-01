# src/test

Integration tests (`*TestIT`, run by failsafe against Redis started by `redis-maven-plugin`) and resources. Every test class is currently `@Ignore`d.

## Subfolders
- `java`: tests under `org/dragonrider/cache` and `org/dragonrider/store`.
- `resources`: `dragon-rider.xml`, `logback.xml`, `test-phoenix-nest-applicationContext.xml`.
