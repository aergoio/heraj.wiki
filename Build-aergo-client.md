# Build AergoClient

[AergoClient](https://github.com/aergoio/heraj/wiki/aergoclient)
```java
final AergoClient aergoClient = new AergoClientBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build();
```

[AergoEitherClient](https://github.com/aergoio/heraj/wiki/aergoeitherclient)
```java
final AergoEitherClient aergoClient = new AergoClientBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .buildEither();
```

[AergoAsyncClient](https://github.com/aergoio/heraj/wiki/aergoasyncclient)
```java
final AergoAsyncClient aergoClient = new AergoClientBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .buildAsync();
```