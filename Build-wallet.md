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

In case of _Secure_, you have to bind [java keystore](https://docs.oracle.com/javase/7/docs/api/java/security/KeyStore.html)
```java
final Wallet wallet = new WalletBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withNonceRefresh(3, 1000L, TimeUnit.MILLISECONDS)
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build(WalletType.Secure);

final java.security.KeyStore keyStore = java.security.KeyStore.getInstance("PKCS12");
final String keyStorePath = "your_store_path";
final String keyStorePasword = "your_store_password";
try {
  keyStore.load(new FileInputStream(keyStorePath),
      keyStorePasword.toCharArray());
} catch (CertificateException | IOException e) {
  // make keystore if not exists
  keyStore.load(null, keyStorePasword.toCharArray());
}
wallet.bindKeyStore(keyStore);

...

// if you save any key to the keystore, you have to store key store
wallet.storeKeyStore(keyStorePath, keyStorePasword);
```