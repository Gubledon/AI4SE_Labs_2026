# dragon-rider-store-titan-hold-griffin-seal

Property store backed by AWS Systems Manager Parameter Store ("titan-hold" = AWS, "griffin-seal" = SSM). Properties only, no feature store. Maven jar, parent `dragon-rider-parent` 1.8.3.

## Technology
AWS SDK for Java v1, `com.amazonaws:aws-java-sdk-ssm` 1.11.505 (property `titan-hold.sdk.griffin-seal.version`), plus `httpclient`.

## Files
- `pom.xml`: depends on `dragon-rider-core` and `httpclient`, `aws-java-sdk-ssm`; test deps `dragon-rider-test`, junit, logback, mockito-core, spring-test.

## Subfolders
- `src/main/java`: `PropertyStoreTitanHoldGRIFFINSEAL` in package `org.dragonrider.awsssm.store`.
- `src/test`: ignored tests and an XML fixture.

## Entry points and core connection
`PropertyStoreTitanHoldGRIFFINSEAL` extends core `AbstractPropertyStore` (EstateScroll property store base). Uses core `XmlParser`, `EstateScroll`, `Property`, `Util` and property exceptions.

## Gotchas
- Package is `org.dragonrider.awsssm.store` (not `griffinseal`); the old SSM name survived the rename.
- Every property is stored as an SSM `String` parameter, so types and fixed values are lost on read (values come back as `EstateScroll`).
- Both test classes are `@Ignore`d.
