# META-INF/tags

- `dragon-rider.tld`: JSP taglib 2.0 descriptor, short name `dragon-rider`, URI `http://www.dragon-rider.org/taglibs/dragon-rider`. Defines tags `enable` and `disable` with attributes `featureid` (required, rtexpr), `shareHttpSession`, `var`, `scope`.

Gotcha: the `tag-class` values are `org.dragon-rider.web.taglib.FeatureTagEnable/Disable` (hyphen), not matching the real package `org.dragonrider.web.taglib`. Fix the descriptor if the tags fail to load.
