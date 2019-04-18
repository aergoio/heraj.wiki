# Build aergo client

## Configuration

When building client, you can configure client.

### addConfiguration

Add configuration with key and value

```java
AergoClient aergoClient = new AergoClientBuilder()
   .addConfiguration("key", "value")
   .build();
```

### withEndpoint

Configure endpoint for node

```java
AergoClient aergoClient = new AergoClientBuilder()
   .withEndpoint("localhost:7845")
   .build();
```

### withNonBlockingConnect

Connect to the node using netty

```java
AergoClient aergoClient = new AergoClientBuilder()
   .withNonBlockingConnect()
   .build();
```

### withBlockingConnect

Connect to the node using okhttp

```java
AergoClient aergoClient = new AergoClientBuilder()
   .withBlockingConnect()
   .build();
```

### withTimeout

Set timeout for each request. If send request takes long time, it may be timed out.

```java
AergoClient aergoClient = new AergoClientBuilder()
   .withTimeout(10, TimeUnit.SECONDS) // 10 seconds timeout
   .build();
```

### withRetry

Retry for all failure case.

```java
AergoClient aergoClient = new AergoClientBuilder()
   .withRetry(3, 10, TimeUnit.SECONDS) // 3 retry for 10 seconds interval
   .build();
```