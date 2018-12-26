Wallet an interface between keystore and aergochain. You can save, export key and sign using wallet. Wallet have 3 type
```java
Naive          : stores the key in memory as an encrypted way. It remove all the stored key on exit.
Secure         : stores the key in a binded java keystore.
ServerKeyStore : stores the key in a server key store.
```
If you just want a testing, use _Naive_ type. Otherwise, use _Secure_ of _ServerKeyStore_ type.

Now let's check how to make wallet. You can build wallet with _WalletBuilder_
```java
Wallet wallet = new WalletBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withNonceRefresh(3, 1000L, TimeUnit.MILLISECONDS)
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build(WalletType.Naive);
```
Wallet can have multiple setting by calling _withxx_ method. For more information about it, [see](https://github.com/aergoio/heraj/wiki/strategy)

In case of _Secure_, you have to bind [java keystore](https://docs.oracle.com/javase/7/docs/api/java/security/KeyStore.html)
```java
Wallet wallet = new WalletBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withNonceRefresh(3, 1000L, TimeUnit.MILLISECONDS)
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build(WalletType.Secure);

java.security.KeyStore keyStore = java.security.KeyStore.getInstance("PKCS12");
String keyStorePath = "your_store_path";
String keyStorePasword = "your_store_password";
try {
  keyStore.load(new FileInputStream(keyStorePath),
      keyStorePassword.toCharArray());
} catch (CertificateException | IOException e) {
  // make keystore if not exists
  keyStore.load(null, keyStorePassword.toCharArray());
}
wallet.bindKeyStore(keyStore);

...

// you have to call it to store stored key into local jus
wallet.storeKeyStore(keyStorePath, keyStorePasword);
```