# org/dragonrider/runeward/test

Sample services used by the `@Flip` tests, one subpackage per scenario. Each scenario pairs an interface carrying `@Flip` with English/French implementations.

## Subfolders
- `context/`: strategy driven by a `ToggleContext`.
- `exception/`: `ApplicationException` test helper.
- `goodbye/`: `alterBean` and `alterClazz` variants.
- `greeting/`: greeting service pair and its test.
- `limit/`: ignored invalid-parameter test.
- `noalterbean/`: `@Flip` without an alternative.
- `noannotation/`: beans declared in XML, no stereotype annotations.
- `service/`: `@Service` and `@Repository` stereotypes with a type-level `@Flip`.
- `wholeclass/`: `@Flip` on the whole interface.
