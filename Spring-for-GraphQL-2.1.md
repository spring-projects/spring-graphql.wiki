## Upgrading From Spring for GraphQL 2.0

### Baseline upgrades

Spring for GraphQL 2.1 now requires [Spring Framework 7.1](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes) and [GraphQL Java 26.0](https://github.com/graphql-java/graphql-java/releases/tag/v26.0) as its baseline.

## New and Noteworthy

### HTTP Transport updates

The [GraphQL over HTTP specification](https://graphql.github.io/graphql-over-http/draft/) has reached draft status and we are following closely.

GraphQL supports three operation types (`QUERY`, `MUTATION`, `SUBSCRIPTION`), but some transport requests are considered idempotent and shouldn't accept `MUTATION` operations. We are now [enforcing which operation types are allowed](https://docs.spring.io/spring-graphql/reference/2.1-SNAPSHOT/request-execution.html#execution.operationtypes) at runtime, depending on protocol information.

This behavior change unlocks the [support for HTTP GET requests](https://docs.spring.io/spring-graphql/reference/2.1-SNAPSHOT/transports.html#server.transports.http.get) and [the new HTTP QUERY](https://docs.spring.io/spring-graphql/reference/2.1-SNAPSHOT/transports.html#server.transports.http.query) on the server side.

### WebSocket resource management

You can now configure the `maxSubscriptionsPerSession` on the `GraphQlWebSocketHandler`. This will help you to better [manage resources used by your application deployment](https://docs.spring.io/spring-graphql/reference/2.1-SNAPSHOT/transports.html#server.transports.websocket.resources).