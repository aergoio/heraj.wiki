# Send aergo

One of the most important thing is sending aergo. Aergo is money. So you have to make it correctly. To send aergo is to making a transaction which send aergo. Process is simple.

1. Build raw transaction (from, to, amount, nonce is necessary)
2. Sign the raw transaction
3. Commit signed transaction

You can send aergo by doing all the previous process. Preferred way is to just use a simple api method _send_.

## Build transaction and commit

Using recipient address

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// assume key is stored
...

// unlock account
AccountAddress sender = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
String password = "password";
Authentication authentication  = Authentication.of(sender, password);
wallet.unlock(authentication);

// build RawTransaction
AccountAddress recipient = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
BytesValue payload = new BytesValue("I am payload".getBytes());
RawTransaction rawTransaction = RawTransaction.newBuilder()
    .from(wallet.getAccount())
    .to(recipient)
    .amount("10000", Unit.AER)
    .nonce(wallet.incrementAndGetNonce())
    .fee(Fee.of(Aer.of("100", Unit.AER), 5)) // optional
    .payload(payload) // optional
    .build();

// sign transaction
Transaction signed = wallet.sign(rawTransaction);

// commit transaction
TxHash txHash = wallet.commit(signed);

// get commited transaction
Transaction queried = wallet.getTransaction(txHash);

// check whether a transaction is confirmed
System.out.println(queried.isConfirmed());

// close wallet
wallet.close();
```

Using recipient name

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// assume key is stored
...

// unlock account
AccountAddress sender = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
String password = "password";
Authentication authentication  = Authentication.of(sender, password);
wallet.unlock(authentication);

// build RawTransaction
String recipientName = "namenamename";
BytesValue payload = new Bytesvalue("I am payload".getBytes());
RawTransaction rawTransaction = RawTransaction.newBuilder()
    .from(wallet.getAccount())
    .to(recipientName)
    .amount("10000", Unit.AER)
    .nonce(wallet.incrementAndGetNonce())
    .fee(Fee.of(Aer.of("100", Unit.AER), 5)) // optional
    .payload(payload) // optional
    .build();

// sign transaction
Transaction signed = wallet.sign(rawTransaction);

// commit transaction
TxHash txHash = wallet.commit(signed);

// get commited transaction
Transaction queried = wallet.getTransaction(txHash);

// check whether a transaction is confirmed
System.out.println(queried.isConfirmed());

// close wallet
wallet.close();
```

# Send

Send api do build, sign and commit one automatically. Make sure binded account is unlocked.

Using recipient address

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// assume key is stored
...

// unlock account
AccountAddress sender = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
String password = "password";
Authentication authentication  = Authentication.of(sender, password);
wallet.unlock(authentication);

// recipient
AccountAddress recipient = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

// send without payload
wallet.send(recipient , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5));

// send with payload
BytesValue payload = new Bytesvalue(new byte[] {1, 2, 3});
wallet.send(recipient , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5), payload);

// close wallet
wallet.close();
```

Using recipient name

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// assume key is stored
...

// unlock account
AccountAddress sender = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
String password = "password";
Authentication authentication  = Authentication.of(sender, password);
wallet.unlock(authentication);

// recipient
String recipientName = "namenamename";

// send without payload
wallet.send(recipientName , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5));

// send with payload
BytesValue payload = new Bytesvalue(new byte[] {1, 2, 3});
wallet.send(recipientName , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5), payload);

// close wallet
wallet.close();
```