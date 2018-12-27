One of the most important thing is sending aergo. Aergo is money. So you have to make it correctly. To send aergo is to making a transaction which send aergo. Process is simple. 
1. Build raw transaction (from, to, amount, nonce, fee is necessary)
2. Sign the raw transaction
3. Commit signed transaction

You can do it with wallet api
```java
// assume wallet is created and unlocked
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

Or you can send aergo by recipient name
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

It's too complicated. So, we provide a simple api **send**
```java
// with address
AccountAddress recipient = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
BytesValue payload = new Bytesvalue(new byte[] {1, 2, 3});
wallet.send(recipient , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5));
wallet.send(recipient , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5), payload);
```
```java
// with name
String recipientName = "namenamename";
BytesValue payload = new Bytesvalue(new byte[] {1, 2, 3});
wallet.send(recipientName , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5));
wallet.send(recipientName , Aer.of("100", Unit.GAER), Fee.of(Aer.of("100", Unit.AER), 5), payload);
```