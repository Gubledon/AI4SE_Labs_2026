# strategy/time

Time-based strategies.

- `ReleaseDateFlipStrategy`: param `releaseDate`, format `yyyy-MM-dd-HH:mm` (`DATE_PATTERN`). `evaluate` is `new Date().after(releaseDate)`; ignores context and store. Bad dates throw `IllegalArgumentException`.
- `OfficeHourStrategy`: per-weekday hour intervals (`"monday":["08:00-12:00", ...]`) plus `publicHolidays` and `specialOpenings` params. The current time can be overridden through the `ToggleContext` key `overridedDate` (a `Calendar`), useful in tests.
- `HourInterval` (final): `HH:mm` interval used by `OfficeHourStrategy`.

Gotcha: both classes keep a static `SimpleDateFormat` (`SDF` / `SDF_DATE`), which is not thread-safe.
