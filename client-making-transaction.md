# Commit transaction

Commit transaction has 3 process

1. Build raw transaction (from, to, amount, nonce, fee is necessary)
2. Sign the raw transaction
3. Commit signed transaction

## With key holding account

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// create an account
Account account = new AccountFactory().create(new AergoKeyGenerator().create());

// make a transaction
RawTransaction rawTransaction = Transaction.newBuilder()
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

// unlock key in a server keystore
aergoClient.getKeyStoreOperation().unlock(Authentication.of(account.getAddress(), password));

// make a transaction
RawTransaction rawTransaction = Transaction.newBuilder()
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
System.out.println("TxHash: " + txHash);

// lock key in a server keystore after use it
aergoClient.getKeyStoreOperation().lock(Authentication.of(account.getAddress(), password));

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

Account account = ...

try {
  aergoClient.getTransactionOperation().commit(signedTransaction);
} catch(Exception e) {
  // nonce error occurred
}

// bind recent state
account.bindState(aergoClient.getState(account.getAddress));

// make a transaction
// Remember, this is mandatory to re-build transaction since nonce is used to calculate txhash
RawTransaction rawTransaction = Transaction.newBuilder()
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