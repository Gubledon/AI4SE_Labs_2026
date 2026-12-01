# org.dragonrider.heraldhall (tests)

Tests drive the shell in-process by calling `processor.evaluate("...")`.

## Files
- `AbstractCommandLineTest.java`: base class. Before each test it creates `DragonRiderHeraldHallProcessor("dragonrider-heraldhall-config.xml")` and redirects `System.out`/`System.err` into byte buffers; has `assertOutputContains(...)`.
- `TestNotConnected.java`: help, list, invalid command and `connect` to an unknown env.
- `TestConnected.java`: `connect dev -u admin -p admin`, then runs conf, ls, features, properties, audit toggles, enable/disable, groups, grant (including invalid calls with missing options).
- `AnsiTerminalTest.java`: enums, `OSUtil`/`AnsiTerminal` private constructors via reflection, `print` for each OS, and `simuMain` that starts `MainHeraldHall.main` in a thread for 1 second and interrupts it.
- `ParserTest.java`: only prints commons-cli parse results of `connectOptions()`, no assertions.

## Gotchas
- Most tests assert little beyond "does not throw".
- The config file name used by the tests differs from the resource file name in `src/test/resources` (`dragon-rider-herald-hall-config.xml`); this probably fails to load as is. I did not run the tests.
- `cleanUpStreams` sets `System.out` to null after the class.
