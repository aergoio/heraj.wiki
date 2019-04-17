# Key management

To use wallet, you have to save key and unlock it.

## Save

_Naive_, _ServerKeyStore_ wallet.

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive); // or WalletType.ServerKeyStore

// make an new aergo key and save it
AergoKey key = new AergoKeyGenerator().create();
String password = "password";
wallet.saveKey(key, password);

// unlock to use it
Authentication authentication = new Authentication(key.getAddress(), password);
wallet.unlock(authentication);

// do your logic

// remember to close it
wallet.close();
```

_Secure_ wallet.

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Secure);

// load keystore
java.security.KeyStore keyStore = java.security.KeyStore.getInstance("PKCS12");
String keyStorePath = "your_store_path";
String keyStorePassword = "your_store_password";
try {
  keyStore.load(new FileInputStream(keyStorePath), keyStorePassword.toCharArray());
} catch (CertificateException | IOException e) {
  // make keystore if not exists
  keyStore.load(null, keyStorePassword.toCharArray());
}

// bind keystore
wallet.bindKeyStore(keyStore);

// make an new aergo key and save it
AergoKey key = new AergoKeyGenerator().create();
String password = "your_password";
wallet.saveKey(key, password);

// unlock to use it
Authentication authentication = new Authentication(key.getAddress(), password);
wallet.unlock(authentication);

// do your logic

// remember to close it
wallet.close();
```

## Unlock, Lock

You can unlock or lock with authentication which used in storing key.

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// make authentication here, address is an account address of stored key
AccountAddress address = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
String password = "password";
Authentication authentication  = Authentication.of(address, password);

// unlock account to use it
wallet.unlock(authentication);

// do your logic

// lock account
wallet.lock(authentication);

// close wallet
wallet.close();
```

## Store keystore information

In case of _Naive_ type, storing has no meaning. All the keystore informations are lost on program exit. For the _ServerKeyStore_ case, all key informations are automatically stored in server keystore. You don't have to do extra thing. But in **_Secure_** case, you have to explicitly store it.

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Secure);

// load keystore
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

// bind keystore
wallet.bindKeyStore(keyStore);

// make an new aergo key and save it
AergoKey key = new AergoKeyGenerator().create();
String password = "password";
wallet.saveKey(key, password);

// do your logic

// store keystore information
wallet.storeKeyStore(keyStorePath, keyStorePassword);

// close wallet
wallet.close()
```