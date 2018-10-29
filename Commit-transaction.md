# Commit transaction

### With key

```java
// build aergo client
final AergoClient aergoClient = new AergoClientBuilder()
      .addStrategy(new NettyConnectStrategy("localhost:7845"))
      .addStrategy(new SimpleTimeoutStrategy(10000L))
      .build();

// make an account object
final AergoKey aergoKey = AergoKey.of("47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z");
final Account account = ClientManagedAccount.of(aergoKey);

// build transaction
final Transaction transaction = new Transaction();
transaction.setSender(account);
transaction.setRecipient(
  AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"));
transaction.setAmount(10);
transaction.setNonce(account.nextNonce());

// sign transaction
final Signature signature = aergoClient.getAccountOperation().sign(account, transaction);
transaction.setSignature(signature);

// commit
final TxHash txHash = aergoClient.getTransactionOperation().commit(transaction);

// query
final Transaction queried = aergoClient.getTransactionOperation().getTransaction(txHash);
System.out.println(queried);

// close aergo client
aergoClient.close();
```

### With password

```java
// build aergo client
final AergoClient aergoClient = new AergoClientBuilder()
      .addStrategy(new NettyConnectStrategy("localhost:7845"))
      .addStrategy(new SimpleTimeoutStrategy(10000L))
      .build();

// make an account object
final Account account = ServerManagedAccount.of(AccountAddress.of(() -> "AmM25FKSK1gCqSdUPjnvESsauESNgfZUauHWp7R8Un3zHffEQgTm"));

// unlock account to sign it
aergoClient.getAccountOperation().unlock(Authentication.of(account.getAddress(), "password"));

// build transaction
final Transaction transaction = new Transaction();
transaction.setSender(account);
transaction.setRecipient(
  AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"));
transaction.setAmount(10);
transaction.setNonce(account.nextNonce());

// sign transaction
final Signature signature = aergoClient.getAccountOperation().sign(account, transaction);
transaction.setSignature(signature);

// commit
final TxHash txHash = aergoClient.getTransactionOperation().commit(transaction);

// query
final Transaction queried = aergoClient.getTransactionOperation().getTransaction(txHash);
System.out.println(queried);

// lock account
aergoClient.getAccountOperation().lock(Authentication.of(account.getAddress(), "password"));

// close aergo client
aergoClient.close();
```