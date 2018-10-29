# Getting started

This article provides basic usage of heraj including downloading, creating account, commit transaction.

### Download

#### Maven
```sh
<repositories>
  <repository>
    <id>jcenter</id>
    <url>https://jcenter.bintray.com</url>
  </repository>
</repositories>

...

<dependencies>
  <dependency>
    <groupId>io.aergo</groupId>
    <artifactId>heraj-transport</artifactId>
    <version>${RECENT_VERSION}</version>
  </dependency>
</dependencies>
```

#### Gradle
```sh
repositories {
  jcenter()
}

...

dependencies {
  implementation 'io.aergo:heraj-transport:${RECENT_VERSION}'
}
```

### Build AergoClient

```java
final AergoClient aergoClient = new AergoClientBuilder()
      .addStrategy(new NettyConnectStrategy("localhost:7845"))
      .addStrategy(new SimpleTimeoutStrategy(10000L))
      .build();
```

### Create account with key
```java
final AergoKey aergoKey = new AergoKeyGenerator().create();
final Account account = ClientManagedAccount.of(aergoKey);
```

### Build transaction
```java
final Transaction transaction = new Transaction();
transaction.setSender(account);
transaction.setRecipient(
  AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"));
transaction.setAmount(10);
transaction.setNonce(account.nextNonce());
```

### Sign transaction
```java
final Signature signature = aergoClient.getAccountOperation().sign(account, transaction);
transaction.setSignature(signature)
```

### Commit transaction
```java
final TxHash txHash = aergoClient.getTransactionOperation().commit(transaction);
```

Note: commit would throws exception since new account has no balance. To avoid it, run aergosvr with test mode by settting flag in config.toml.
```
enabletestmode = true
```

### Query transaction
```java
final Transaction queried = aergoClient.getTransactionOperation().getTransaction(txHash);
System.out.println(queried);
```

### Total
```java
final AergoClient aergoClient = new AergoClientBuilder()
      .addStrategy(new NettyConnectStrategy("localhost:7845"))
      .addStrategy(new SimpleTimeoutStrategy(10000L))
      .build();

final AergoKey aergoKey = new AergoKeyGenerator().create();
final Account account = ClientManagedAccount.of(aergoKey);

final Transaction transaction = new Transaction();
transaction.setSender(account);
transaction.setRecipient(
  AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"));
transaction.setAmount(10);
transaction.setNonce(account.nextNonce());

final Signature signature = aergoClient.getAccountOperation().sign(account, transaction);
transaction.setSignature(signature);

final TxHash txHash = aergoClient.getTransactionOperation().commit(transaction);
final Transaction queried = aergoClient.getTransactionOperation().getTransaction(txHash);
System.out.println(queried);
```