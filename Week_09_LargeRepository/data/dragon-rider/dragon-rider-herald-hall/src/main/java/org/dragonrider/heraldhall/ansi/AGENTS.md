# org.dragonrider.heraldhall.ansi

ANSI escape-code helpers for coloured console output.

## Files
- `AnsiTerminal.java`: main class (private constructor, static methods). `setup(fg, bg, attr)` builds `ESC[attr;fg;bgm`. Helpers `white/yellow/red/cyan/green(text)`, `foreGroundColor`, `textAttribute`, `print(text[, os])` and log lines `logInfo/logWarn/logError` with a timestamp. Uses jansi `AnsiConsole.out` on Windows, `System.out` otherwise.
- `AnsiConstants.java`: interface with PREFIX (`ESC[`), SEPARATOR, POSTFIX.
- `AnsiForegroundColor.java`, `AnsiBackGroundColor.java`: enums of 8 colors with codes 30-37 and 40-47.
- `AnsiTextAttribute.java`: enum CLEAR, BOLD, LIGHT, DARK, UNDERLINE, REVERSE, HIDDEN.
- `package-info.java`: package javadoc.

Depends on `../util` (`OSUtil`, `OSSupported`) and jansi.
