When building client, you can configure client.

## addConfiguration

add configuration with key and value
```java
AergoClient aergoClient = new AergoClientBuilder()
   .addConfiguration("key", "value")
   .build();
```

### withEndPoint

configure endpoint for node
```java
AergoClient aergoClient = new AergoClientBuilder()
   .withEndPoint("localhost:7845")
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

### withTracking

Use zipkin tracking
```java
AergoClient aergoClient = new AergoClientBuilder()
   .withTracking()
   .build();
```

### withTimeout

Set timeout for each request. Note that if connection refused, this would not work. Timeout is applied only for connected case. If you successfully connect to the node and send request and it's take long time, then it may be timed out. 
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