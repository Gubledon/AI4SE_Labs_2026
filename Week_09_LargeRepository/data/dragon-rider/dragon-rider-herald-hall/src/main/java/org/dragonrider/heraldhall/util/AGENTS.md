# org.dragonrider.heraldhall.util

Operating system detection, used to choose how to print ANSI codes.

## Files
- `OSUtil.java`: `getCurrentOS()` reads `os.name` once and caches the result: contains "win" -> WINDOWS, "mac" -> OS_X, "nix"/"nux"/"aix" -> UNIX, "sunos" -> SOLARIS. Returns null for anything else (callers treat null as plain `System.out`).
- `OSSupported.java`: enum WINDOWS, OS_X, UNIX, SOLARIS with a `getName()`.
- `package-info.java`: package javadoc.
