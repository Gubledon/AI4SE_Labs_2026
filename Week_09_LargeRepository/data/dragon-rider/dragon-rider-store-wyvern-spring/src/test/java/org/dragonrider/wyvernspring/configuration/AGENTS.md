# org/dragonrider/wyvernspring/configuration

## Files
- `ESConfigurationTest`: `@Configuration` with `@EnableElasticsearchRepositories`. Reads `elasticsearch.host` and `elasticsearch.ports` (`;`-separated) from properties, builds a `TransportClient` and an `ElasticsearchTemplate` bean. Uses the test-scope `spring-data-elasticsearch`; the main code does not use it.
