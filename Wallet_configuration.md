When building wallet, you can configure wallet.

### addConfiguration

add configuration with key and value
```java
Wallet wallet = new WalletBuilder()
   .addConfiguration("key", "value")
   .build();
```

### withEndPoint

configure endpoint for node
```java
Wallet wallet = new WalletBuilder()
   .withEndPoint("localhost:7845")
   .build();
```

### withNonBlockingConnect

Connect to the node using netty
```java
Wallet wallet = new WalletBuilder()
   .withNonBlockingConnect()
   .build();
```

### withBlockingConnect

Connect to the node using okhttp
```java
Wallet wallet = new WalletBuilder()
   .withBlockingConnect()
   .build();
```

### withTracking

Use zipkin tracking
```java
Wallet wallet = new WalletBuilder()
   .withTracking()
   .build();
```

### withTimeout

Set timeout for each request. Note that if connection refused, this would not work. Timeout is applied only for connected case. If you successfully connect to the node and send request and it's take long time, then it may be timed out. 
```java
Wallet wallet = new WalletBuilder()
   .withTimeout(10, TimeUnit.SECONDS) // 10 seconds timeout
   .build();
```

### withRetry

Retry for all failure case.
```java
Wallet wallet = new WalletBuilder()
   .withRetry(3, 10, TimeUnit.SECONDS) // 3 retry for 10 seconds interval
   .build();
```

### withNonceRefresh

If request failed with nonce related exception, synchronize cached nonce value with blockchain and send request again. This is similar with _withRetry_. But it's calculated after all other strategies (eg. _withRetry_, _withTimeout_, ...) are applied.
```java
Wallet wallet = new WalletBuilder()
   .withNonceRefresh(3, 10, TimeUnit.SECONDS) // 3 nonce refresh for 10 seconds interval
   .build();
```
