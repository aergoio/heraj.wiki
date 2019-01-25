# Build wallet

Wallet an interface to use aergochain with keystore. You can save, export key and sign using wallet throughout keystore. And you can commit transaction, deploy/execute/query smart contract using wallet. Additionaly, you don't have to consider an nonce of account since wallet caches nonce and refresh if nonce error occurred.

Wallet has 3 type distinguished by the way storing aergo key

```sh
Naive          : stores the key in memory as an encrypted way. It remove all the stored key on exit.
Secure         : stores the key in a binded java keystore.
ServerKeyStore : stores the key in a server key store.
```

If you just want a testing, use _Naive_ type. Otherwise, _Secure_ or _ServerKeyStore_ type is preferred. You can build wallet with _WalletBuilder_. Wallet can have multiple setting by calling _withxx_ method. For more information about it, see [wallet configuration](https://github.com/aergoio/heraj/wiki/wallet_configuration)

## Naive, ServerKeyStore

Usage of _Naive_, _ServerKeystore_ wallet is same. Just use corresponding type to build argument.

_Naive_ wallet

```java
// build Naive wallet
Wallet wallet = new WalletBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withNonceRefresh(3, 1000L, TimeUnit.MILLISECONDS)
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build(WalletType.Naive);

// do your logic
...

// remember to close it
wallet.close();
```

_ServerKeyStore_ wallet

```java
// build ServerKeyStore wallet
Wallet wallet = new WalletBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withNonceRefresh(3, 1000L, TimeUnit.MILLISECONDS)
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build(WalletType.ServerKeyStore);

// do your logic
...

// remember to close it
wallet.close();
```

## Secure

In case of _Secure_, you have to bind [java keystore](https://docs.oracle.com/javase/7/docs/api/java/security/KeyStore.html).

```java
// build Secure wallet
Wallet wallet = new WalletBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withNonceRefresh(3, 1000L, TimeUnit.MILLISECONDS)
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build(WalletType.Secure);

// create java keystore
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

// bind java keystore to the wallet
wallet.bindKeyStore(keyStore);

// do your logic
...

// REMEMBER that you have to store the keystore to save the stored key information.
// if don't you will loss it.
wallet.storeKeyStore(keyStorePath, keyStorePassword);

// remember to close it
wallet.close();
```