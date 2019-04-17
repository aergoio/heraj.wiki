# Build wallet

Wallet provides an interface to keystore. It provides saving, exporting key and signing with a key stored in it. Also you can do all the interaction with aergochain. Additionaly, you don't have to consider an nonce of account. Wallet caches nonce and refresh on nonce error.

Wallet has 3 type distinguished by the way storing aergo key

```sh
Naive          : stores the key in memory as an encrypted way. It lose all the stored key infos on exit.
Secure         : stores the key in a binded java keystore.
ServerKeyStore : stores the key in a server key store.
```

If you just want a testing, use _Naive_ type. Otherwise, _Secure_ or _ServerKeyStore_ type is preferred. You can build wallet with _WalletBuilder_. Wallet can have multiple setting by calling _withxx_ method.

## Configuration

### addConfiguration

add configuration with key and value

```java
Wallet wallet = new WalletBuilder()
   .addConfiguration("key", "value")
   .build(WalletType.Naive);
```

### withEndPoint

configure endpoint for node

```java
Wallet wallet = new WalletBuilder()
   .withEndPoint("localhost:7845")
   .build(WalletType.Naive);
```

### withNonBlockingConnect

Connect to the node using netty

```java
Wallet wallet = new WalletBuilder()
   .withNonBlockingConnect()
   .build(WalletType.Naive);
```

### withBlockingConnect

Connect to the node using okhttp

```java
Wallet wallet = new WalletBuilder()
   .withBlockingConnect()
   .build(WalletType.Naive);
```

### withTimeout

Set timeout for each request. If send request takes long time, it may be timed out.

```java
Wallet wallet = new WalletBuilder()
   .withTimeout(10, TimeUnit.SECONDS) // 10 seconds timeout
   .build(WalletType.Naive);
```

### withRetry

Retry for all failure case.

```java
Wallet wallet = new WalletBuilder()
   .withRetry(3, 10, TimeUnit.SECONDS) // 3 retry for 10 seconds interval
   .build(WalletType.Naive);
```

### withRefresh

If request failed with nonce related exception, synchronize cached nonce value with blockchain and send request again. It also refreshes invalid chain id hash case.
This is similar with _withRetry_. But it's calculated after all other strategies (eg. _withRetry_, _withTimeout_, ...) are applied.

```java
Wallet wallet = new WalletBuilder()
   .withRefresh(3, 10, TimeUnit.SECONDS) // 3 refresh for 10 seconds interval
   .build(WalletType.Naive);
```

## Building Naive, ServerKeyStore wallet

Usage of _Naive_, _ServerKeystore_ wallet are the same. Just use corresponding type to build argument.

_Naive_ wallet

```java
// build Naive wallet
Wallet wallet = new WalletBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withRetry(3, 5, TimeUnit.SECONDS)
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRefresh(3, 1000L, TimeUnit.MILLISECONDS)
    .build(WalletType.Naive);

// do your logic

// remember to close it
wallet.close();
```

_ServerKeyStore_ wallet

```java
// build ServerKeyStore wallet
Wallet wallet = new WalletBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withRefresh(3, 1000L, TimeUnit.MILLISECONDS)
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build(WalletType.ServerKeyStore);

// do your logic

// remember to close it
wallet.close();
```

## Building Secure type

In case of _Secure_, you have to bind [java keystore](https://docs.oracle.com/javase/7/docs/api/java/security/KeyStore.html).

```java
// build Secure wallet
Wallet wallet = new WalletBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withRefresh(3, 1000L, TimeUnit.MILLISECONDS)
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build(WalletType.Secure);

// create java keystore
java.security.KeyStore keyStore = java.security.KeyStore.getInstance("PKCS12");
String keyStorePath = "your_store_path";
String keyStorePassword = "your_store_password";
try {
  keyStore.load(new FileInputStream(keyStorePath), keyStorePassword.toCharArray());
} catch (CertificateException | IOException e) {
  // make keystore if not exists
  keyStore.load(null, keyStorePassword.toCharArray());
}

// bind java keystore to the wallet
wallet.bindKeyStore(keyStore);

// do your logic

// REMEMBER. you have to store the keystore to save the stored key information.
// if don't you will loss it.
wallet.storeKeyStore(keyStorePath, keyStorePassword);

// remember to close it
wallet.close();
```