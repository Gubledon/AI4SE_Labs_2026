# strategy/el

Strategy that combines the state of other features with a boolean expression.

- `ExpressionFlipStrategy`: param `expression`. The expression can be overridden at runtime via the `ToggleContext` key `expression`. Parsed expressions are cached per string. For evaluation it computes a status map of all features in the store: enabled features with a (non-expression) strategy are evaluated, others use their enable flag. If the feature has no stored expression, `evaluate` returns `true`.
- `ExpressionParser` (final, static): turns an expression string into a tree. Operators from `ExpressionOperator`: `|` (OR), `&` (AND), `!` (NOT), with parentheses.
- `ExpressionNode`: tree node evaluated against the status map (`evalue`).
- `ExpressionOperator`: enum OR/AND/NOT with their characters.

Gotcha: nested expression strategies are not evaluated (features using `ExpressionFlipStrategy` are taken as their plain enable flag), and each evaluation reads the whole store with `readAll()`.
