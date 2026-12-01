# src/test/resources

## Files
- `application.properties`: plain key=value file with `a=AMER`, `b=12`, `c=12.5`, `d=true`, `e=hello`, `f=12,13,14`, `g=DEBUG`. Loaded by `PropertiesConfiguration` in `PropertyStoreGuildCharterTest`.
- `dragon-rider-configuration.xml`: dragon-rider schema file with typed sample properties (`propInt`, `propLong`, `propBool`, `propList`, `propEmptyList`, `name`, ...) used to test the typed getters of `DragonCharter`.
- `dragon-rider-properties.xml`: dragon-rider schema file with properties `a` to `g` (`a` has fixed values, `g` is a log-level type).
