# Making transaction

## Send

You can make a transaction by sending aergo.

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


BytesValue payload = new BytesValue(new byte[] {1, 2, 3});

/* send with address */

// address recipient
AccountAddress recipient = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

// send without payload
wallet.send(recipient , Aer.of("100", Unit.GAER));

// send with payload
wallet.send(recipient , Aer.of("100", Unit.GAER), payload);


/* send with name */

// name recipient
String recipientName = "namenamename";

// send without payload
wallet.send(recipientName , Aer.of("100", Unit.GAER));

// send with payload
wallet.send(recipientName , Aer.of("100", Unit.GAER), payload);


// close wallet
wallet.close();
```

## Build transaction and commit

You can make a transaction with transaction builder.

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
    .payload(payload)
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