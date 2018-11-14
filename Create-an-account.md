# Create an account

We can create an account either key or password. An account created with key is not stored in server keystore unless explicitly imported. But an account created with password is stored in server keystore. Server keystore holds encrypted private key encrypted with a password. So we have to unlock with password before use it.

## Create with a key.

Create an account with a new aergo key.
```java
final AergoKey aergoKey = new AergoKeyGenerator().create();
final Account account = ClientManagedAccount.of(aergoKey);
```

Create an account with encrypted private key.
```java
// encrypted with key "password"
final String encodedEncryptedPrivateKey = "47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z"

// "password" should be same as a key used in encrypt
final AergoKey aergoKey = AergoKey.of(encodedEncryptedPrivateKey, "password");
```

### Export

We can export private key as encrypted private key with encrypt key.
```java
// encrypted with key "password"
final String encryptedKey = aergoKey.getEncodedEncryptedPrivateKey("password")
```

## Create with a password

Create an account with password.
```java
final AergoClient aergoClient = new AergoClientBuilder()
      .addStrategy(new NettyConnectStrategy("localhost:7845"))
      .addStrategy(new SimpleTimeoutStrategy(10000L))
      .build();

final Account account = aergoClient.getAccountOperation().create("password");
```

Or you can import private key with encryptd private key.
```java
// encrypted with "password"
final String encodedEncryptedKey = "47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z";
final EncryptedPrivateKey encryptedKey = EncryptedPrivateKey.of(() -> encodedEncryptedKey);

// "password" is used to decrypt
// "newpassword" is used to store encrypted private key with an encrypt key "newpassword".
final Account account = aergoClient.getAccountOperation().importKey(encryptedKey, "password", "newpassword");
```

### Export

We can export private key with authentication.
```java
// encrypted with  "password"
final EncryptedPrivateKey encryptedKey = aergoClient.getAccountOperation()
  .exportKey(Authentication.of(account.getAddress(), "password"));
final String encodedEncryptedKey = encryptedKey.toString();
```