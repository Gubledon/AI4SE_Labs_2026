# store (tests)

Both classes extend `PropertyStoreTestSupport` from `dragon-rider-test`, use the path `/Dev/dragonrider` and are `@Ignore`d at class level. They create properties `a` and `b` in `setUp` and call `clear()` in `tearDown`, so they need real AWS credentials and region.

## Files
- `PropertyStoreTitanHoldGRIFFINSEALTest`: path validation tests (`"Toto"`, `"/Toto/"` throw `IllegalArgumentException`) and overrides of `readOKFixed`, `updateOK`, `clear`. `updateKOInvalidValue` and `updateOKProperties` are ignored because everything is stored as String.
- `PropertyStoreTitanHoldGRIFFINSEALIT`: same plus `loadXML` / `loadXMLNotExist` for `loadFromXMLFile`.

## Gotchas
- The IT calls `loadFromXMLFile("dragonrider-properties.xml")`, but the resource is `dragon-rider-properties.xml`.
- The IT uses `Map` in `clear()` but no `java.util.Map` import is visible in the file, so it may not compile.
