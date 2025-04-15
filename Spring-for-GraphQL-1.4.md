_This is a preview of the Spring for GraphQL  1.4 release, scheduled for May 2025._

## Upgrading From Spring for GraphQL 1.3

### Baseline upgrades

Spring for GraphQL 1.4 now requires [GraphQL Java 23.0](https://github.com/graphql-java/graphql-java/releases/tag/v23.0) and [Java DataLoader 4.0.0](https://github.com/graphql-java/java-dataloader/releases/tag/v4.0.0).

### `ArgumentValue<T>` deprecated

`org.springframework.graphql.data.ArgumentValue` is now deprecated in favor of `org.springframework.graphql.FieldValue`, as a direct replacement. This does not alter the behavior of the original type. See the "FieldValue client support" section next for more information.



## New and Noteworthy


### Aligning with the GraphQL over HTTP specification

The [GraphQL over HTTP draft specification](https://graphql.github.io/graphql-over-http/draft/) is making good progress, so we have decided to fully align with it for our 1.4 release. Previous versions of Spring for GraphQL already supported the official `"application/graphql-response+json"`, and it has been our default response media type for a while now.

Usually, GraphQL HTTP clients should expect 4xx/5xx HTTP responses if the server is unavailable, security credentials are missing or if the request body is not valid JSON. The remaining gap with this new specification was about the HTTP response status behavior in case of complete GraphQL engine failures. With recent changes, `"application/graphql-response+json"` responses will also use `4xx` statuses if the GraphQL document sent by the client cannot be parsed or is considered invalid by the GraphQL engine. We are keeping the former behavior when clients request the `"application/json"` media type.

This change is a step towards a better understanding of GraphQL exchanges by platforms and tools in production, using the HTTP response status. This does not replace the need for dedicated GraphQL metrics and traces. See our [existing observability support](https://docs.spring.io/spring-graphql/reference/observability.html).


### New Transport features

In addition to supporting the GraphQL over HTTP spec, we keep on improving our transport support. This new version brings performance improvements for Servlet-based applications, keep-alive for subscriptions over Server Sent Events and global HTTP timeout support with [the new WebGraphQlInterceptor](https://docs.spring.io/spring-graphql/reference/1.4/request-execution.html#execution.timeout).

When a transport client closes the connection early, the cancellation signal is now propagated to data fetchers. This means that reactive data fetchers operations will be cancelled in-flight and further data fetching calls (blocking or reactive) will be avoided. This is done for you automatically and should save server resources in such cases.


### Better Federation support

Spring for GraphQL upgrades to Apollo GraphQL Federation 5.3.0 and refines our Federation support. We know support `DataLoader` arguments for `@EntityMapping` methods; this has been requested by GraphQL Java Kickstart developers migrating to our stack.

Also, our schema inspection feature now detects and reports federated entities not covered by any `@EntityMapping` method. This gives you the confidence that your entire schema is implemented by the application.

### DataLoader observations

The Spring for GraphQL instrumentation creates Micrometer Observations for GraphQL requests and `DataFetcher` operations. Some data fetching operations are relying on [batch loading calls](https://docs.spring.io/spring-graphql/reference/controllers.html#controllers.batch-mapping) to avoid the "N+1 problem". In previous generations, one would not see the difference between a "full" data fetching operation and one that simply delegates to `DataLoader` for loading efficiently entries in a batch operation.

This version adds a [new `"graphql.dataloader"` observation](https://docs.spring.io/spring-graphql/reference/1.4-SNAPSHOT/observability.html#observability.server.dataloader) that times data loading operations. With this change, recorded traces are much more precise as we clearly when the "N+1 problem" happens for a given GraphQL request.

### `FieldValue<T>` client support

In addition to the [existing server side support for binding values from the request as controller arguments](https://docs.spring.io/spring-graphql/reference/1.4-SNAPSHOT/controllers.html#controllers.schema-mapping.fieldvalue), this new version also supports [`FieldValue` on the client side for input objects and binding to client response entities](https://docs.spring.io/spring-graphql/reference/1.4-SNAPSHOT/client.html#client.fieldvalue).

### Documentation improvements

Our reference documentation now better explains when and how [local GraphQL contexts can be used in Spring applications](https://docs.spring.io/spring-graphql/reference/1.4-SNAPSHOT/controllers.html#controllers.schema-mapping.localcontext) with annotated controllers.