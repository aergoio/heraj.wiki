You can send aergo by recipient address
```java
final AccountAddress recipient = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
wallet.send(recipient , Aer.of("100", Unit.GAER), Fee.getDefaultFee());
```

Or you can send aergo by recipient name
```java
final String recipientName = "somename1234"
wallet.send(recipientName , Aer.of("100", Unit.GAER), Fee.getDefaultFee());
```