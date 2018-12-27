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
final AccountAddress address = AccountAddress.of("your_address");
String password = "your_password";
final Authentication auth = Authentication.of(address , password);
wallet.lock(auth);
```

Note, if you are using _Secure_ type wallet, you have to store keystore to apply to local storage
```java
final AergoKey key = new AergoKeyGenerator().create();
final String password = "your_password";
wallet.saveKey(key, password);

...

final String keyStorePath = "your_store_path";
final String keyStorePasword = "your_store_password";
wallet.storeKeyStore(keyStorePath, keyStorePasword);
```