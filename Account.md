# Account

There are 2 type of account.

## ClientManagedAccount
Client managed account is an account whose key is generated or stored in a client side. It can easily generated with AergoKey.

```java
final AergoKey aergoKey = new AergoKeyGenerator().create();
final ClientManagedAccount account = ClientManagedAccount.of(aergoKey);
```

### Export & Import
We can export private key as encrypted private key with encrypt key.
```java
final String encryptedKey = account.getKey().getEncodedEncryptedPrivateKey("password")

or

final String encryptedKey = aergoKey.getEncodedEncryptedPrivateKey("password")
```

It can be imported easily.
```java
// "password" should be same as a key used in encrypt
final AergoKey aergoKey = AergoKey.of(encryptedKey, "password");
```

## ServerManagedAccount
ServerManagedAccount is an account whose key is stored in server keystore with encrypted.

```java
final AergoClient aergoClient = new AergoClientBuilder()
      .addStrategy(new NettyConnectStrategy("localhost:7845"))
      .addStrategy(new SimpleTimeoutStrategy(10000L))
      .build();

final ServerManagedAccount account = aergoClient.getAccountOperation().create("password");
```

### Export & Import
We can export private key as encrypted private key with origin password.
```java
// encrypted with  "password"
final EncryptedPrivateKey encryptedKey = aergoClient.getAccountOperation()
  .exportKey(Authentication.of(account.getAddress(), "password"));
final String encodedEncryptedKey = encryptedKey.toString(); 
```

It can be imported to a server with new password. 
```java
final EncryptedPrivateKey encryptedKey = EncryptedPrivateKey.of(() -> encodedEncryptedKey);
// "password" is used to decrypt
// "newpassword" is used to store encrypted private key with encrypt key "newpassword".
aergoClient.getAccountOperation().importKey(encryptedKey, "password", "newpassword");
```

## Export & Import interchangeably
We can export from server and import to aergokey of client
```java
final ServerManagedAccount account = aergoClient.getAccountOperation().create("password");
final EncryptedPrivateKey encryptedKey = aergoClient.getAccountOperation()
    .exportKey(Authentication.of(account.getAddress(), "password"));

final AergoKey key = AergoKey.of(encryptedKey.toString(), "password");
final ClientManagedAccount imported = ClientManagedAccount.of(key);
```

And also we can export from client and import to server
```java
final AergoKey aergoKey = new AergoKeyGenerator().create();
final ClientManagedAccount created = ClientManagedAccount.of(aergoKey);

final EncryptedPrivateKey encryptedPrivateKey =
    EncryptedPrivateKey.of(() -> created.getKey().getEncodedEncryptedPrivateKey("password"));
final ServerManagedAccount imported =
    aergoClient.getAccountOperation().importKey(encryptedPrivateKey, "password", "newpassword");
```