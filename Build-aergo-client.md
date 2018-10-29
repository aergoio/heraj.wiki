# Build AergoClient

AergoClient is a simple client with context.
```java
AergoClient aergoClient = new AergoClientBuilder()
        .addStrategy(new NettyConnectStrategy("localhost:7845"))
        .addStrategy(new SimpleTimeoutStrategy(10000L))
        .build();
```

For more about strategy, see [Strategy](https://github.com/aergoio/heraj/wiki/Strategy)