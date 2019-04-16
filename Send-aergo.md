# Send aergo

One of the most important thing is sending aergo. Aergo is money. So you have to make it correctly. To send aergo is to making a transaction which send aergo. Process is simple.

1. Build raw transaction (from, to, amount, nonce is necessary)
2. Sign the raw transaction
3. Commit signed transaction

You can send aergo by doing all the previous process. Preferred way is to just use a simple api method _send_.

# Send

Sending api does build, sign and commit it automatically. Make an account is unlocked.

Using recipient address

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// save key
AergoKey key = new AergoKeyGenerator().create();
String password = "password";
wallet.saveKey(key, password);

// unlock account
AccountAddress sender = key.getAddress();
Authentication authentication  = Authentication.of(sender, password);
wallet.unlock(authentication);

// recipient
AccountAddress recipient = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

// send without payload
wallet.send(recipient , Aer.of("100", Unit.GAER));

// send with payload
BytesValue payload = new BytesValue(new byte[] {1, 2, 3});
wallet.send(recipient , Aer.of("100", Unit.GAER), payload);

// close wallet
wallet.close();
```

Using recipient name

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// save key
AergoKey key = new AergoKeyGenerator().create();
String password = "password";
wallet.saveKey(key, password);

// unlock account
AccountAddress sender = key.getAddress();
Authentication authentication  = Authentication.of(sender, password);
wallet.unlock(authentication);

// recipient
String recipientName = "namenamename";

// send without payload
wallet.send(recipientName , Aer.of("100", Unit.GAER));

// send with payload
BytesValue payload = new BytesValue(new byte[] {1, 2, 3});
wallet.send(recipientName , Aer.of("100", Unit.GAER), payload);

// close wallet
wallet.close();
```

## Build transaction and commit

Using recipient address

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// save key
AergoKey key = new AergoKeyGenerator().create();
String password = "password";
wallet.saveKey(key, password);

// unlock account
AccountAddress sender = key.getAddress();
Authentication authentication  = Authentication.of(sender, password);
wallet.unlock(authentication);

// build RawTransaction
ChainIdHash chainIdHash = wallet.getChainIdHash();
AccountAddress recipient = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
BytesValue payload = new BytesValue("I am payload".getBytes());
RawTransaction rawTransaction = RawTransaction.newBuilder(chainIdHash)
 .from(wallet.getAccount())
 .to(recipient)
 .amount("10000", Unit.AER)
 .nonce(wallet.incrementAndGetNonce())
 .payload(payload) // optional
 .build();

// sign transaction
Transaction signed = wallet.sign(rawTransaction);

// commit transaction
TxHash txHash = wallet.commit(signed);

// get commited transaction
Transaction queried = wallet.getTransaction(txHash);

// check if it's confirmed
System.out.println(queried.isConfirmed());

// close wallet
wallet.close();
```