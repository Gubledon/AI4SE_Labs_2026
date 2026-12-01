# lab

Prototype classes for a "property-based" feature model. These are not tests; they contain no `@Test` methods.

## Files
- `PropertyFeature`: `Property<Feature>` wrapper, a feature stored as a property.
- `RelicVaultOverPropertyStore`: `AbstractRelicVault` backed by a `PropertyStore`. Only `enable`, `disable`, `exist`, `create` are implemented; `read`, `readAll`, `delete`, `update`, group and role methods are `TODO` stubs returning null/doing nothing.
- `ConditionalProperty`, `PropertyEvaluationStrategy`, `PropertyExecutionContext`: sketch of conditional property evaluation.

## Gotchas
- Nothing in `org.dragonrider.test` was seen using these; do not treat them as a working store.
