One of the most important thing is sending aergo. Aergo is money. So you have to make it correctly. To send aergo is to making a transaction which send aergo. Process is simple. 
1. Build raw transaction (from, to, amount, nonce, fee is necessary)
2. Sign the raw transaction
3. Commit signed transaction

You can send aergo by doing all the previous process. Preferred way is to just use a simple api method _send_.

# Build transaction and commit

Using account address
```java
AccountAddress recipient = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
BytesValue payload = new Bytesvalue(new byte[0]);
RawTransaction rawTransaction = RawTransaction.newBuilder()
    .from(wallet.getCurrentAccount())
    .to(recipient)
    .amount("10000", Unit.AER)
    .nonce(wallet.incrementAndGetNonce())
    .fee(Fee.of(Aer.of("100", Unit.AER), 5)) // if not set, set as Fee.getDefaultFee()
    .payload(payload) // optional
    .build();
Transaction signed = wallet.sign(rawTransaction);
TxHash txHash = wallet.commit(signed);
```

Using account name
```java
// assume wallet is created and unlocked
String recipientName = "namenamename";
BytesValue payload = new Bytesvalue(new byte[] {1, 2, 3});
RawTransaction rawTransaction = RawTransaction.newBuilder()
    .from(wallet.getCurrentAccount())
    .to(recipientName)
    .amount("10000", Unit.AER)
    .nonce(wallet.incrementAndGetNonce())
    .fee(Fee.of(Aer.of("100", Unit.AER), 5)) // if not set, set as Fee.getDefaultFee()
    .payload(payload) // optional
    .build();
Transaction signed = wallet.sign(rawTransaction);
TxHash txHash = wallet.commit(signed);
```

# Send

Using account address
```java
AccountAddress recipient = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
BytesValue payload = new Bytesvalue(new byte[] {1, 2, 3});
wallet.send(recipient , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5));
wallet.send(recipient , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5), payload);
```

Using account name
```java
String recipientName = "namenamename";
BytesValue payload = new Bytesvalue(new byte[] {1, 2, 3});
wallet.send(recipientName , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5));
wallet.send(recipientName , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5), payload);
```