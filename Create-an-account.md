# Create

## Create with a key.

Create an account with a new aergo key.
```java
AergoKey key = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(key);
```

Create an account with encrypted private key.
```java
// encrypted with key "password"
String encodedEncryptedPrivateKey = "47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z"
String password = "password";

// "password" should be same as a key used in encrypt
AergoKey key = AergoKey.of(encodedEncryptedPrivateKey, password);
Account account = new AccountFactory().create(key);
```

## Create with address

You can create an account with address.
```java
AccountAddress accountAddress = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
Account account = new AccountFactory().create(accountAddress);
```

## With server keystore

Create account by saving key in the server keystore encrypted with password.
```java
AergoClient aergoClient = new AergoClientBuilder()
      .addStrategy(new NettyConnectStrategy("localhost:7845"))
      .addStrategy(new SimpleTimeoutStrategy(10000L))
      .build();

String password = "password";
Account account = aergoClient.getKeyStoreOperation().create(password);
```

Or you can import private key with encrypted private key.
```java
// encrypted with "password"
EncryptedPrivateKey encryptedKey = EncryptedPrivateKey.of("47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z");

// "password" is used to decrypt
// "newpassword" is used to store encrypted private key with an encrypt key "newpassword".
Account account = aergoClient.getAccountOperation().importKey(encryptedKey, "password", "newpassword");
```

# Export

## From key
We can export private key as encrypted private key with encrypt password.
```java
Account account = ...;
String encryptPassword = "password";
String encryptedKey = account.getKey().export(encryptPassword).getEncoded();
```

## From server keystore

We can export private key with authentication.
```java
AergoClient aergoClient = new AergoClientBuilder()
      .addStrategy(new NettyConnectStrategy("localhost:7845"))
      .addStrategy(new SimpleTimeoutStrategy(10000L))
      .build();

String password = "password";
Account account = aergoClient.getKeyStoreOperation().create(password);
String encryptedKey = aergoClient.getAccountOperation()
        .exportKey(Authentication.of(account.getAddress(), password)).getEncoded();
```