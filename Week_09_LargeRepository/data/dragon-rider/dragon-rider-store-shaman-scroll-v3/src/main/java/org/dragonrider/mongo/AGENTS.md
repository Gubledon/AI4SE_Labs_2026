# org/dragonrider/mongo

Root package of the MongoDB backend.

## Files
- `ShamanScrollConstants.java`: default names (database `dragonrider`; collections `dragonrider_feature`, `dragonrider_property`, `dragonrider_event`), Mongo field names for features (`_id`, `enable`, `description`, `strategy`, `expression`, `groupname`, `customProperties`, `roles`) and properties (`name`, `description`, `fixedValues`, `type`, `value`), and `$set`. Private constructor.

## Subfolders
- `mapper/`: conversion between core beans and Mongo `Document`s.
- `store/`: the three store implementations.
