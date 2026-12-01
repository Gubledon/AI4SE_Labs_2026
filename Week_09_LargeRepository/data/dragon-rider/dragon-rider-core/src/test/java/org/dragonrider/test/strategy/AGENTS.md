# test/strategy

Tests for toggle strategies (flipping rules). Each test extends `AbstractDragonRiderTest` and loads its own XML fixture from `src/test/resources`.

## Files
- `ClientFilterStrategyTest` -> `test-clientFilterStrategy.xml`
- `ServerFilterStrategyTest` -> `test-serverFilterStrategy.xml`
- `OfficeHourStrategyTest` -> `test-strategy-officehour.xml`
- `PonderationStrategyTest` -> `test-ponderationStrategy-ok.xml` / `-ko.xml`
- `ReleaseDateFlipStrategyTest` -> `test-releaseDateStrategyTest-ok.xml`

## Subfolders
- `el/`: expression-language strategy and parser tests.
