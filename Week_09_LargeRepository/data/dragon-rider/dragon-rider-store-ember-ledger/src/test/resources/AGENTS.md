# src/test/resources

## Important files
- `dragon-rider-properties.xml`: properties `a` (with fixedValues) to `g` in the dragon-rider XML format; loaded as `dragonrider-properties.xml` by the tests' `InMemoryPropertyStore`.
- `dragon-rider-configuration.xml`: typed sample properties (`propInt`, `propString`, `propBool`, `propList`, ...).
- `application.properties`: flat key=value copy of properties `a` to `g` (`a=AMER`, `b=12`, ...); comment says it only reuses property names as keys.

## Gotchas
- The tests refer to `dragonrider-properties.xml` (no dash after "dragon"), while the file here is `dragon-rider-properties.xml`.
