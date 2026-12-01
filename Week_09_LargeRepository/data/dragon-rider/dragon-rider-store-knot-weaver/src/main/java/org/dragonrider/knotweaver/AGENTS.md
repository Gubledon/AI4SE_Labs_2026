# org/dragonrider/knotweaver

Graph model definition and all Cypher text for the Neo4j-backed store.

## Files
- `DragonRiderKnotWeaverConstants`: node attribute names (`uid`, `enable`, `roles`, `description`, `type`, `initParams`, `name`, `value`, `fixedValues`) and every Cypher query as a `public static final String` (exists, read, enable/disable, group queries, role updates, deletes, delete-all). Result alias is `NB` for counts.
- `DragonRiderKnotWeaverLabels` (enum implementing neo4j `Label`): `DRAGONRIDER_FEATURE`, `DRAGONRIDER_FEATURE_GROUP`, `DRAGONRIDER_PROPERTY` (standalone property), `DRAGONRIDER_FEATURE_PROPERTY` (property owned by a feature), `DRAGONRIDER_FLIPPING_STRATEGY` (toggle doctrine).
- `DragonRiderKnotWeaverRelationShips` (enum implementing `RelationshipType`): `STRATEGY_OF`, `MEMBER_OF` (feature to group), `PROPERTY_OF` (property to feature).
- `package-info.java`: Javadoc only.

## Subfolders
- `mapper`: Node to core-bean conversion.
- `store`: the store implementations.

## Notes
- The labels enum is used with `valueOf(label)` when reading neighbours of a feature, so any new label stored on a neighbour node must also exist in the enum.
