# With key holding account

```java
// make aergo client object
final AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint(hostname)
    .withNonBlockingConnect()
    .build();

// create an account
final Account account = new AccountFactory().create(new AergoKeyGenerator().create());

// make a transaction
final RawTransaction rawTransaction = Transaction.newBuilder()
    .from(account)
    .to(AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"))
    .amount("10", Unit.GAER)
    .nonce(account.incrementAndGetNonce())
    .build();

// sign a transaction
final Transaction signedTransaction =
    aergoClient.getAccountOperation().sign(account, rawTransaction);

// commit request
final TxHash txHash = aergoClient.getTransactionOperation().commit(signedTransaction);
System.out.println("TxHash: " + txHash);

// close aergo client
aergoClient.close();
```

# With server keystore

```java
// make aergo client object
final AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint(hostname)
    .withNonBlockingConnect()
    .build();

// create an account
final String password = "password";
final Account account = aergoClient.getKeyStoreOperation().create(password);

// unlock key in a server keystore
aergoClient.getKeyStoreOperation().unlock(Authentication.of(account.getAddress(), password));

// make a transaction
final RawTransaction rawTransaction = Transaction.newBuilder()
    .from(account)
    .to(AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"))
    .amount("10", Unit.GAER)
    .nonce(account.incrementAndGetNonce())
    .build();

// sign a transaction
final Transaction signedTransaction =
    aergoClient.getAccountOperation().sign(account, rawTransaction);

// commit request
final TxHash txHash = aergoClient.getTransactionOperation().commit(signedTransaction);
System.out.println("TxHash: " + txHash);

// lock key in a server keystore after use it
aergoClient.getKeyStoreOperation().lock(Authentication.of(account.getAddress(), password));

// close aergo client
aergoClient.close();
```

# TroubleShooting

## Nonce error

In case of nonce error, bind recent account state to the account
```java
try {
  aergoClient.getTransactionOperation().commit(signedTransaction);
} catch(Exception e) {
  // nonce error occurred
}
account.bindState(aergoClient.getState(account.getAddress));

// make a transaction. Remember, this is mandatory to re-build transaction since nonce is used to calculate txhash
final RawTransaction rawTransaction = Transaction.newBuilder()
    .from(account)
    .to(AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"))
    .amount("10", Unit.GAER)
    .nonce(account.incrementAndGetNonce())
    .build();

// sign a transaction
final Transaction signedTransaction =
    aergoClient.getAccountOperation().sign(account, rawTransaction);

// commit request
final TxHash txHash = aergoClient.getTransactionOperation().commit(signedTransaction);
```

## Amount error
In case of amount error, just buy Aergo!!!
