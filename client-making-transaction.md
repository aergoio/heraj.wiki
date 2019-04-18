# Making transaction

## With key holding account

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// create an account with an kew key
AergoKey key = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(key);

// get chain id hash
ChainIdHash chainIdHash = aergoClient.getBlockchainOperation().getChainIdHash();

// make a transaction
RawTransaction rawTransaction = Transaction.newBuilder(chainIdHash)
    .from(account)
    .to(AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"))
    .amount("10", Unit.GAER)
    .nonce(account.incrementAndGetNonce())
    .build();

// sign a transaction
Transaction signedTransaction = aergoClient.getAccountOperation().sign(account, rawTransaction);

// commit request
TxHash txHash = aergoClient.getTransactionOperation().commit(signedTransaction);
System.out.println("TxHash: " + txHash);

// close client
aergoClient.close();
```

## With server keystore

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// create an account
String password = "password";
Account account = aergoClient.getKeyStoreOperation().create(password);

// make authentication to lock / unlock
Authentication authentication = Authentication.of(account.getAddress(), password);

// unlock key in a server keystore
aergoClient.getKeyStoreOperation().unlock(authentication);

// get chain id hash
ChainIdHash chainIdHash = aergoClient.getBlockchainOperation().getChainIdHash();

// make a transaction
RawTransaction rawTransaction = Transaction.newBuilder(chainIdHash)
    .from(account)
    .to(AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"))
    .amount("10", Unit.GAER)
    .nonce(account.incrementAndGetNonce())
    .build();

// sign a transaction
Transaction signedTransaction = aergoClient.getAccountOperation().sign(account, rawTransaction);

// commit request
TxHash txHash = aergoClient.getTransactionOperation().commit(signedTransaction);
System.out.println("TxHash: " + txHash);

// lock key in a server keystore after use it
aergoClient.getKeyStoreOperation().lock(authentication);

// close client
aergoClient.close();
```

## TroubleShooting

### Nonce error

In case of nonce error, bind recent account state to the account

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// make an account with key
String exportedKey = "47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z";
String password = "password";
AergoKey key = AergoKey.of(exportedKey, password);
Account account = new AccountFactory().create(key);

// get chain id hash
ChainIdHash chainIdHash = aergoClient.getBlockchainOperation().getChainIdHash();

try {
  // make a transaction
  RawTransaction rawTransaction = Transaction.newBuilder(chainIdHash)
      .from(account)
      .to(AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"))
      .amount("10", Unit.GAER)
      .nonce(account.incrementAndGetNonce())
      .build();


  Transaction signedTransaction = aergoClient.getAccountOperation().sign(account, rawTransaction);
  aergoClient.getTransactionOperation().commit(signedTransaction);
} catch (RpcCommitException e) {
  // assume nonce error occurred
}

// bind recent state
account.bindState(aergoClient.getAccountOperation().getState(account));

// make a transaction
// Remember, this is mandatory to re-build transaction since nonce is used to calculate txhash
RawTransaction rawTransaction = Transaction.newBuilder(chainIdHash)
    .from(account)
    .to(AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"))
    .amount("10", Unit.GAER)
    .nonce(account.incrementAndGetNonce())
    .build();

// sign a transaction
Transaction signedTransaction =
    aergoClient.getAccountOperation().sign(account, rawTransaction);

// commit request
TxHash txHash = aergoClient.getTransactionOperation().commit(signedTransaction);

// close client
aergoClient.close();
```

### Amount error

In case of amount error, recharge aergo to that account.