# Account

## Aergo key

### Create

```java
// create an new key
AergoKey key = new AergoKeyGenerator().create();
```

### Export

```java
// create an new key
AergoKey key = new AergoKeyGenerator().create();

// export with encrypt key "password"
String password = "password";
String encrypted = key.export(password).getEncoded();
```

### Import

```java
// import encrypted one with decrypt key "password"
String exportedKey = "47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z"
String password = "password";
AergoKey key = AergoKey.of(exportedKey, password);
```

## Account

### Create with key

```java
// create new key. It's signable
AergoKey key = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(key);

// same as key 
AergoKey binded = account.getKey();
```

### Create with address

```java
// create with address. It's not signable unless its stored in a server keystore
AccountAddress accountAddress = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
Account account = new AccountFactory().create(accountAddress);

// null
AergoKey binded = account.getKey();
```

### Nonce managing

```java
// build aergo client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// import aergo key
String exportedKey = "47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z"
String password = "password";
AergoKey key = AergoKey.of(exportedKey, password);

// build account
Account account = new AccountFactory().create(key);

// bind nonce state. if not, default nonce is 0
AccountState state = aergoClient.getAccountOperation().getState(account);
account.bindState(state);

// get used nonce
long usedNonce = account.getRecentlyUsedNonce();

// increment and get next nonce. this is atomic operation
long nextNonce = account.incrementAndGetNonce();

// close client
aergoClient.close();
```