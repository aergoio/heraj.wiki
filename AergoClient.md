# AergoClient

AergoClient is a simple client with context.
```java
AergoClient aergoClient = new AergoClientBuilder()
        .addStrategy(new NettyConnectStrategy("localhost:7845"))
        .addStrategy(new SimpleTimeoutStrategy(10000L))
        .build();
```

There are 5 type of operations.  
* [AccountOperation](#AccountOperation)
* [BlockOperation](#Blockoperation)
* [BlockchainOperation](#BlockchainOperation)
* [TransactionOperation](#TransactionOperation)
* [ContractOperation](#ContractOperation)

## AccountOperation

AccountOperation provides account-related operations.

### list

List addresses.
```java
List<AccountAddress> addresses = aergoClient.getAccountOperation().list();
```

### getState

Get state of an account.  
```java
Account account = aergoClient.getAccountOperation().create("password");
AccountState accountState = aergoClient.getAccountOperation().getState(account);
```

We can get state with account address.
```java
Account account = aergoClient.getAccountOperation().create("password");
AccountState accountState = aergoClient.getAccountOperation().getState(account.getAddress());
```

### lock

Lock a server managed account.
```java
Account account = aergoClient.getAccountOperation().create("password");

// returns true
boolean lockResult = aergoClient.getAccountOperation().lock(Authentication.of(account.getAddress(), "password");
```

This methods has no meaning when account is not stored in a server.
```java
AergoKey key = new AergoKeyGenerator().create();
Account account = ClientManagedAccount.of(key);

// false since an address corresponding to key is not stored in a server
boolean lockResult = aergoClient.getAccountOperation().lock(Authentication.of(account.getAddress(), "password");
```

### unlock

Unlock a server managed account.
```java
Account account = aergoClient.getAccountOperation().create("password");

// returns true
boolean lockResult = aergoClient.getAccountOperation().unlock(Authentication.of(account.getAddress(), "password");
```

This methods has no meaning when account is not stored in server.
```java
AergoKey key = new AergoKeyGenerator().create();
Account account = ClientManagedAccount.of(key);

// false since an address corresponding to key is not stored in a server
boolean unlockResult = aergoClient.getAccountOperation().unlock(Authentication.of(account.getAddress(), "password");
```

### sign

Sign a transaction.
```java
Account account = aergoClient.getAccountOperation().create("password");

Transaction transaction = new Transaction();
Signature signature = aergoClient.getAccountOperation().sign(account, transaction);
transaction.setSignature(signature);
```

We can sign with a client managed account.
```java
AergoKey key = new AergoKeyGenerator().create();
Account account = ClientManagedAccount.of(key);

Transaction transaction = new Transaction();
Signature signature = aergoClient.getAccountOperation().sign(account, transaction);
transaction.setSignature(signature);
```

### verify

Verify a transaction if account has signed or not.
```java
Account account = aergoClient.getAccountOperation().create("password");

Transaction transaction = new Transaction();
// returns false
boolean verifyResult = aergoClient.getAccountOperation().verify(account, transaction);
```
```java
Account account = aergoClient.getAccountOperation().create("password");

Transaction transaction = new Transaction();
Signature signature = aergoClient.getAccountOperation().sign(account, transaction);
transaction.setSignature(signature);
// returns true
boolean verifyResult = aergoClient.getAccountOperation().verify(account, transaction);
```

Verification is also can be done with client managed account.
```java
AergoKey key = new AergoKeyGenerator().create();
Account account = ClientManagedAccount.of(key);

Transaction transaction = new Transaction();
// returns false
boolean verifyResult = aergoClient.getAccountOperation().verify(account, transaction);
```
```java
AergoKey key = new AergoKeyGenerator().create();
Account account = ClientManagedAccount.of(key);

Transaction transaction = new Transaction();
Signature signature = aergoClient.getAccountOperation().sign(account, transaction);
transaction.setSignature(signature);
// returns true
boolean verifyResult = aergoClient.getAccountOperation().verify(account, transaction);
```

### exportKey

Export an encrypted private key with an key which passed by argument. This method has no meaning on client managed account.
```java
Account account = aergoClient.getAccountOperation().create("password");
EncryptedPrivateKey encryptedPrivateKey = aergoClient.getAccountOperation()
    .exportKey(Authentication.of(account.getAddress(), "password"));
```

### importKey

Import an encrypted private key.
```java
AergoKey key = new AergoKeyGenerator().create();
EncryptedPrivateKey encryptedPrivateKey = key.getEncryptedPrivateKey("password");
ServerManagedAccount imported =
    aergoClient.getAccountOperation().importKey(encryptedPrivateKey, "password");
```
```java
String encoded = "${encrypted_privatekey}"
EncryptedPrivateKey encryptedPrivateKey = EncryptedPrivateKey.of(() -> encoded);
ServerManagedAccount imported =
    aergoClient.getAccountOperation().importKey(encryptedPrivateKey, "password");
```

## BlockOperation

BlockOperation provides block-related operations.

### getBlock

By block hash.
```java
BlockHash hash = BlockHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Block block = aergoClient.getBlockOperation().getBlock(hash);
```
By block height.
```java
long height = 10L;
Block block = aergoClient.getBlockOperation().getBlock(height);
```

### listBlockHeaders

`listBlockHeaders` operation do getting block header backward.  
By hash and count.
```java
BlockHash hash = BlockHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
List<BlockHeader> blockHeaders = aergoClient.getBlockOperation().listBlockHeaders(hash, 10);
```
By height and count.
```java
long height = 100L;
List<BlockHeader> blockHeaders = aergoClient.getBlockOperation().listBlockHeaders(height, 10);
```

## BlockchainOperation

BlockchainOperation provides blockchain-related operations.

### getBlockchainStatus

Get blockchain status.
```java
BlockchainStatus status = aergoClient.getBlockchainOperation().getBlockchainStatus();
```

### listPeers

Get blockchain peers.
```java
List<Peer> peers = aergoClient.getBlockchainOperation().listPeers();
```

### getNodeStatus

Get status of current connected node.
```java
NodeStatus nodeStatus = aergoClient.getBlockchainOperation().getNodeStatus();
```

## TransactionOperation

TransactionOperation provides transaction-related operations.

### getTransaction

Get transaction by hash.
```java
TxHash txHash = TxHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Transaction queried = aergoClient.getTransactionOperation().getTransaction(txHash);
```

If a transaction is not confirmed yet, `transaction.isConfirmed()` returns false;
```java
TxHash txHash = TxHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM"); // not confirmed tx hash
// return false
Transaction queried = aergoClient.getTransactionOperation().getTransaction(txHash);
```

### commit

Commit transaction.
```java
// create a server managed account
String password = "password";
ServerManagedAccount account = aergoClient.getAccountOperation().create(password);

// make a transaction
Transaction transaction = new Transaction();
transaction.setNonce(account.nextNonce());
transaction.setAmount(1L);
transaction.setSender(account);
transaction.setRecipient(
    AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"));

// unlock account before sign it
aergoClient.getAccountOperation().unlock(Authentication.of(account.getAddress(), password));

// sign it
Signature signature = aergoClient.getAccountOperation().sign(account, transaction);

// lock after sign it
aergoClient.getAccountOperation().lock(Authentication.of(account.getAddress(), password));

// fill signature with previous one
transaction.setSignature(signature);

// commit request
TxHash txHash = aergoClient.getTransactionOperation().commit(transaction);
```

```java
// create a client managed account
AergoKey key = new AergoKeyGenerator().create();
Account account = ClientManagedAccount.of(key);

// make a transaction
Transaction transaction = new Transaction();
transaction.setNonce(account.nextNonce());
transaction.setAmount(1L);
transaction.setSender(account);
transaction.setRecipient(
    AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"));

// sign it
Signature signature = aergoClient.getAccountOperation().sign(account, transaction);

// fill signature with previous one
transaction.setSignature(signature);

// commit request
TxHash txHash = aergoClient.getTransactionOperation().commit(transaction);
System.out.println(txHash);
```

### send

Commit send transaction. This method automatically fill nonce and sign in a server. Valid only for server managed account. Make sure server managed account is unlocked.
```java
String password = "password";
ServerManagedAccount sender = aergoClient.getAccountOperation().create(password);
AccountAddress recipient = AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

aergoClient.getAccountOperation().unlock(Authentication.of(sender.getAddress(), password));
TxHash txHash = aergoClient.getTransactionOperation().send(sender, recipient, 10L);
aergoClient.getAccountOperation().lock(Authentication.of(sender.getAddress(), password));
```

This is nonsense.
```java
AergoKey key = new AergoKeyGenerator().create();
Account sender = ClientManagedAccount.of(key);
AccountAddress recipient = AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

aergoClient.getAccountOperation().unlock(Authentication.of(sender.getAddress(), password)); // returns false
TxHash txHash = aergoClient.getTransactionOperation().send(sender, recipient, 10L);

// returns false
boolean lockResult = aergoClient.getAccountOperation().lock(Authentication.of(sender.getAddress(), password));
```

## ContractOperation

### deploy

Deploy smart contract code.
```java
// result of aergoluac  --payload ${your_contract}.lua
String contractPayload = "${contract_payload}"
ContractDefinition definition =
    new ContractDefinition(() -> contractPayload, 32, "Someone");
ContractTxHash deployTxHash = aergoClient.getContractOperation().deploy(account,
    definition, Fee.of(1L, 1L));
```

### getReceipt

Get receipt of smart contract deploy/execute transaction.
```java
ContractTxHash deployTxHash = aergoClient.getContractOperation().deploy(account,
    definition, Fee.of(1L, 1L));
ContractTxReceipt definitionReceipt =
    aergoClient.getContractOperation().getReceipt(deployTxHash);
```
```java
ContractTxHash execTxHash = aergoClient.getContractOperation().execute(account,
    execution, Fee.of(1L, 1L));
ContractTxReceipt execReceipt =
    aergoClient.getContractOperation().getReceipt(execTxHash);
```

### getContractInterface

Get contract abi by contract address.
```java
ContractTxReceipt definitionReceipt =
    aergoClient.getContractOperation().getReceipt(deployTxHash);
ContractAddress contractAddress = definitionReceipt.getContractAddress();
ContractInterface contractInterface =
    aergoClient.getContractOperation().getContractInterface(contractAddress);
```

### execute

Execute smart contract invocation.
```java
// define contract execution
ContractFunction executionFunction = contractInterface.findFunction("set").get();
ContractInvocation execution =
    ContractInvocation.of(contractAddress, executionFunction, "key1", "value");
ContractTxHash executionTxHash = aergoClient.getContractOperation().execute(account,
    execution, Fee.of(1L, 1L));
```

### query

Query smart contract status with a pre-defined contract function.
```java
ContractFunction queryFunction = contractInterface.findFunction("get").get();
ContractInvocation query = ContractInvocation.of(contractAddress, queryFunction, "key");
ContractResult queryResult = aergoClient.getContractOperation().query(query);
```
