You can build wallet with _WalletBuilder_

```java
final Wallet wallet = new WalletBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withNonceRefresh(3, 1000L, TimeUnit.MILLISECONDS)
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build(WalletType.Naive);
```

Wallet has 3 type
```java
Naive          : stores the key in memory as an encrypted way. It remove all the stored key on exit.
Secure         : stores the key in a binded java keystore.
ServerKeyStore : stores the key in a server key store.
```


