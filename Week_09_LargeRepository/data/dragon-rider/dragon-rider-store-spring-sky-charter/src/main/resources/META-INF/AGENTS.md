# META-INF

## Files
- `spring.factories`: registers `DragonRiderBootstrapConfiguration` as an `org.springframework.cloud.bootstrap.BootstrapConfiguration`.

## Gotcha
The class name written there is `org.dragon-rider.spring.sky-charter.source.DragonRiderBootstrapConfiguration`. The real class lives in `org.dragonrider.spring.skycharter.source`, so the entry does not resolve as written.
