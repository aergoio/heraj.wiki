# Build aergo client

AergoClient has 3 type
* [AergoClient](https://github.com/aergoio/heraj/wiki/aergoclient)
* [AergoEitherClient](https://github.com/aergoio/heraj/wiki/aergoeitherclient)
* [AergoAsyncClient](https://github.com/aergoio/heraj/wiki/aergoasyncclient)

Building any type of client is almost same. The only difference is what method is used to build client.

## Build

Use _build_ method to build plain AergoClient
```java
AergoClient aergoClient = new AergoClientBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build();
```

## Configuration

Client can have multiple setting by calling _withxx_ method. For more information about it, [see](https://github.com/aergoio/heraj/wiki/client_configuration)