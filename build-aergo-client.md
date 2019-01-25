# Build aergo client

We can build aergoclient with `AergoClientBuilder`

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