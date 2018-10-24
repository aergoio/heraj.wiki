# Strategy

We provides two basic strategy currently. If you don't define any of the strategy, default strategy would be set to context.

```java
// NettyConnectStragety with "localhost:7845"
// SimpleTimeoutStrategy with "5 seconds"
final AergoClient aergoClient = new AergoClientBuilder().build();
```

## NettyConnectStrategy
With NettyConnectStrategy you can set endpoint and port of aergo chain.
```java
final AergoClient aergoClient = new AergoClientBuilder()
        .addStrategy(new NettyConnectStrategy("localhost:7845"))
        .build();
```

## SimpleTimeoutStrategy
With SimpleTimeoutStrategy you can set timeout for each requests.
```java
final AergoClient aergoClient = new AergoClientBuilder()
        .addStrategy(new SimpleTimeoutStrategy(10000L)) // 10 seconds
        .build();
```
```java
final AergoClient aergoClient = new AergoClientBuilder()
        .addStrategy(new SimpleTimeoutStrategy(10L, TimeUnit.SECONDS)) // 10 seconds
        .build();
```