# Build wallet

Wallet an interface to use aergochain with keystore. You can save, export key and sign using wallet throughout keystore. And you can commit transaction, deploy/execute/query smart contract using wallet. Additionaly, you don't have to consider an nonce of account since wallet caches nonce and refresh if nonce error occurred.

Wallet has 3 type distinguished by the way store aergo key
```java
Naive          : stores the key in memory as an encrypted way. It remove all the stored key on exit.
Secure         : stores the key in a binded java keystore.
ServerKeyStore : stores the key in a server key store.
```
If you just want a testing, use _Naive_ type. Otherwise, _Secure_ or _ServerKeyStore_ type is prefered.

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
Wallet can have multiple setting by calling _withxx_ method. For more information about it, [see](https://github.com/aergoio/heraj/wiki/wallet_configuration)


## Secure

Note, in case of _Secure_, you have to bind [java keystore](https://docs.oracle.com/javase/7/docs/api/java/security/KeyStore.html)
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
String keyStorePassword = "your_store_password";
try {
  keyStore.load(new FileInputStream(keyStorePath),
      keyStorePassword.toCharArray());
} catch (CertificateException | IOException e) {
  // make keystore if not exists
  keyStore.load(null, keyStorePassword.toCharArray());
}
wallet.bindKeyStore(keyStore);
```

You have to store the keystore to local to save the saved key information. If don't you may loss the saved key information.
```java
wallet.storeKeyStore(keyStorePath, keyStorePassword);
```