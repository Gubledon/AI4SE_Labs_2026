# property/multi

Abstract bases for multi-valued properties. Each one extends `Property<...>` and implements the matching Java collection interface, so a property can be used directly as a `List`, `Set` or `Map`.

- `AbstractPropertyMultiValued<T, C extends Collection<T>>`: common collection behaviour, list delimiter default `,`.
- `AbstractPropertyList<T>`, `AbstractPropertySet<T>`: list and set variants.
- `AbstractPropertyMap<T, M>`: map variant (string keys).

No concrete subclasses in this module.
