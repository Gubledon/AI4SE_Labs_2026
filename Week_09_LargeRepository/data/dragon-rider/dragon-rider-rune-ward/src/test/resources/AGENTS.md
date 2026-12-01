# src/test/resources

Spring contexts and dragon-rider config for the rune-ward tests.

## Files
- `dragon-rider-test.xml`: features (`AwesomeFeature` enabled, ...) and properties (`a`, `pInt` `PropertyInt`, `c` `PropertyDouble`, `d` `PropertyBoolean`, `today` `PropertyDate`, `pExo` `PropertyExotic`, `logLevel`, ...).
- `applicationContext-dragon-rider-rune-ward-test.xml`: component scan plus a `DragonRider` bean with `autocreate=true`; used by most `@Flip` tests.
- `applicationContext-no-annotation.xml`: `DragonRider`, two XML-declared greeting beans, and `ff.advisor` / `ff.autoproxy` declared explicitly.
- `applicationContext-dragon-rider-placeholder.xml`: component scan, the dragon-rider namespace tag with `fileName="dragon-rider-test.xml"`, `<property-placeholder/>` and a `SampleBean` using placeholders.
- `springctx-dragonridertags-1.xml`, `-2.xml`, `-3.xml`: namespace tag variants (with file, bare, and with `authManager="refManager"`).

## Gotchas
- Names inside the files use hyphens (`org.dragon-rider...`, `dragon-rider:`), while the Java tests reference `dragonrider` file names such as `applicationContext-dragonrider-runeward-test.xml`. They do not match the actual file names here. Rename artefact, not verified at runtime.
