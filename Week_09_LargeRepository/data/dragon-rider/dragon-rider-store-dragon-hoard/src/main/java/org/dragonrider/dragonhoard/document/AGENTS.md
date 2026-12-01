# org.dragonrider.dragonhoard.document

Document beans stored in the database.

## Important files
- `DragonHoardFeature`, `DragonHoardProperty`, `DragonHoardEvent`: extend Ektorp's `DragonHoardDocument` (id/revision handling), Lombok `@Data`. Each has a `@TypeDiscriminator` field `type` and one string field (`feature`, `property` or `event`) holding the JSON of the core object. Feature documents use the feature uid as document id.
