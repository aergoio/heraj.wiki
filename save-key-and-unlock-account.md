# Save key and unlock account

To use wallet, you have to save key and unlock it.
```java
AergoKey key = new AergoKeyGenerator().create();
String password = "your_password";
wallet.saveKey(key, password);

Authentication auth = Authentication.of(key.getAddress(), password);
wallet.unlock(auth);
```

If a key is already saved, just unlock it.
```java
AccountAddress address = AccountAddress.of("your_address");
String password = "your_password";
Authentication auth = Authentication.of(address , password);
wallet.unlock(auth);
```

You can lock with the same authentication.
```java
AccountAddress address = AccountAddress.of("your_address");
String password = "your_password";
Authentication auth = Authentication.of(address , password);
wallet.lock(auth);
```

Note, if you are using _Secure_ type wallet, you have to store keystore to apply to local storage
```java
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

AergoKey key = new AergoKeyGenerator().create();
String password = "your_password";
wallet.saveKey(key, password);

...

// do this
String keyStorePath = "your_store_path";
String keyStorePasword = "your_store_password";
wallet.storeKeyStore(keyStorePath, keyStorePasword);
```