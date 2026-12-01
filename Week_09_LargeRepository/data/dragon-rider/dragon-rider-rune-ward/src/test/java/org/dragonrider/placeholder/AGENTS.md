# org/dragonrider/placeholder

Test for the `<property-placeholder>` feature.

## Files
- `PlaceHolderTest.java`: Spring runner test, `@ContextConfiguration("classpath:applicationContext-dragonrider-placeholder.xml")`.
- `SampleBean.java`: bean with properties `p` and `f`, set in XML from `@dragon-riderProperty{pInt}` and `@dragon-riderFeature{AwesomeFeature}`.
- `PropertyExotic.java`: custom `Property<String>` type, used by `pExo` in `dragon-rider-test.xml`.
