To use wallet, you have to save key and unlock it.
```java
final AergoKey key = new AergoKeyGenerator().create();
final String password = "your_password";
wallet.saveKey(key, password);

final Authentication auth = Authentication.of(key.getAddress(), password);
wallet.unlock(auth);
```

If a key is already saved, just unlock it.
```java
final AccountAddress address = AccountAddress.of("your_address");
final Authentication auth = Authentication.of(address , password);
wallet.unlock(auth);
```