# audit/chart

Serializable data beans for audit charts, returned by `EventRepository` methods. No rendering code.

- `AbstractChart`: base class.
- `PieChart`, `BarChart`, `TimeSeriesChart`: concrete chart types.
- `Serie<V>`: one data series.
