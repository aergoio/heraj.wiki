# AergoEitherClient

AergoEitherClient is a error handling client with context. It use [ResultOrError](https://github.com/aergoio/heraj/wiki/ResultOrError) data structure.
```java
AergoEitherClient aergoClient = new AergoClientBuilder()
        .addStrategy(new NettyConnectStrategy("localhost:7845"))
        .addStrategy(new SimpleTimeoutStrategy(10000L))
        .buildEither();
```

There are 5 type of operations.  
* [AccountEitherOperation](#AccountEitherOperation)
* [BlockEitherOperation](#Blockoperation)
* [BlockchainEitherOperation](#BlockchainEitherOperation)
* [TransactionEitherOperation](#TransactionEitherOperation)
* [ContractEitherOperation](#ContractEitherOperation)

## AccountEitherOperation

AccountEitherOperation provides account-related operations with error handling.

### list

List addresses.
```java
List<AccountAddress> addresses = aergoClient.getAccountEitherOperation().list().getResult();
```

### getState

Get state of an account.  
```java
Account account = aergoClient.getAccountEitherOperation().create("password").getResult();
AccountState accountState = aergoClient.getAccountEitherOperation().getState(account).getResult();
```

We can get state with account address.
```java
Account account = aergoClient.getAccountEitherOperation().create("password").getResult();
AccountState accountState = aergoClient.getAccountEitherOperation().getState(account.getAddress()).getResult();
```

### lock

Lock a server managed account.
```java
Account account = aergoClient.getAccountEitherOperation().create("password").getResult();

// returns true
boolean lockResult = aergoClient.getAccountEitherOperation().lock(Authentication.of(account.getAddress(), "password").getResult();
```

This methods has no meaning when account is not stored in a server.
```java
AergoKey key = new AergoKeyGenerator().create();
Account account = ClientManagedAccount.of(key).getResult();

// false since an address corresponding to key is not stored in a server
boolean lockResult = aergoClient.getAccountEitherOperation().lock(Authentication.of(account.getAddress(), "password").getResult();
```

### unlock

Unlock a server managed account.
```java
Account account = aergoClient.getAccountEitherOperation().create("password").getResult();

// returns true
boolean lockResult = aergoClient.getAccountEitherOperation().unlock(Authentication.of(account.getAddress(), "password").getResult();
```

This methods has no meaning when account is not stored in server.
```java
AergoKey key = new AergoKeyGenerator().create();
Account account = ClientManagedAccount.of(key).getResult();

// false since an address corresponding to key is not stored in a server
boolean unlockResult = aergoClient.getAccountEitherOperation().unlock(Authentication.of(account.getAddress(), "password").getResult();
```

### sign

Sign a transaction.
```java
Transaction transaction = new Transaction();
aergoClient.getAccountEitherOperation().sign(account, transaction).ifPresent(transaction::setSignature);
```

### verify

Verify a transaction if account has signed or not.
```java
Transaction transaction = new Transaction();

// throws exception
aergoClient.getAccountEitherOperation().verify(account, transaction)
    .getOrThrows(() -> new IllegalArgumentException("Transaction is not signed by account"));
```

```java
Transaction transaction = new Transaction();
aergoClient.getAccountEitherOperation().sign(account, transaction).ifPresent(transaction::setSignature);

// do not throws exception
aergoClient.getAccountEitherOperation().verify(account, transaction)
    .getOrThrows(() -> new IllegalArgumentException("Transaction is not signed by account"));
```

### exportKey

Export an encrypted private key with an key which passed by argument. This method has no meaning on client managed account.
```java
Account account = aergoClient.getAccountEitherOperation().create("password");
EncryptedPrivateKey encryptedPrivateKey = aergoClient.getAccountEitherOperation()
    .exportKey(Authentication.of(account.getAddress(), "password")).getResult();
```

### importKey

Import an encrypted private key.
```java
AergoKey key = new AergoKeyGenerator().create();
EncryptedPrivateKey encryptedPrivateKey = key.getEncryptedPrivateKey("password");
ServerManagedAccount imported =
    aergoClient.getAccountEitherOperation().importKey(encryptedPrivateKey, "password").getResult();
```
```java
String encoded = "${encrypted_privatekey}"
EncryptedPrivateKey encryptedPrivateKey = EncryptedPrivateKey.of(() -> encoded);
ServerManagedAccount imported =
    aergoClient.getAccountEitherOperation().importKey(encryptedPrivateKey, "password").getResult();
```

## BlockEitherOperation

BlockEitherOperation provides block-related operations with error handling.

### getBlock

By block hash.
```java
BlockHash hash = BlockHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Block block = aergoClient.getBlockEitherOperation().getBlock(hash).getResult();
```
By block height.
```java
long height = 10L;
Block block = aergoClient.getBlockEitherOperation().getBlock(height).getResult();
```

### listBlockHeaders

`listBlockHeaders` operation do getting block header backward.  
By hash and count.
```java
BlockHash hash = BlockHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
List<BlockHeader> blockHeaders = aergoClient.getBlockEitherOperation().listBlockHeaders(hash, 10).getResult();
```
By height and count.
```java
long height = 100L;
List<BlockHeader> blockHeaders = aergoClient.getBlockEitherOperation().listBlockHeaders(height, 10).getResult();
```

## BlockchainEitherOperation

BlockchainEitherOperation provides blockchain-related operations with error handling.

### getBlockchainStatus

Get blockchain status.
```java
BlockchainStatus status = aergoClient.getBlockchainEitherOperation().getBlockchainStatus().getResult();
```

### listPeers

Get blockchain peers.
```java
List<Peer> peers = aergoClient.getBlockchainEitherOperation().listPeers().getResult();
```

### getNodeStatus

Get status of current connected node.
```java
NodeStatus nodeStatus = aergoClient.getBlockchainEitherOperation().getNodeStatus().getResult();
```

## TransactionEitherOperation

TransactionEitherOperation provides transaction-related operations with error handling.

### getTransaction

Get transaction by hash.
```java
TxHash txHash = TxHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Transaction queried = aergoClient.getTransactionEitherOperation().getTransaction(txHash).getResult();
```

If a transaction is not confirmed yet, `transaction.isConfirmed()` returns false;
```java
TxHash txHash = TxHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM"); // not confirmed tx hash
// return false
Transaction queried = aergoClient.getTransactionEitherOperation().getTransaction(txHash).getResult();
```

### commit

Commit transaction.
```java
// create a server managed account
String password = "password";
ServerManagedAccount account = aergoClient.getAccountEitherOperation().create(password);

// unlock account before sign it
aergoClient.getAccountEitherOperation().unlock(Authentication.of(account.getAddress(), password)).getResult();

// make a transaction
Transaction transaction = new Transaction();
transaction.setNonce(account.nextNonce());
transaction.setAmount(1L);
transaction.setSender(account);
transaction.setRecipient(
    AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg"));
aergoClient.getAccountEitherOperation().sign(account, transaction).ifPresent(transaction::setSignature);

// lock after sign it
aergoClient.getAccountEitherOperation().lock(Authentication.of(account.getAddress(), password)).getResult();

// commit request
TxHash txHash = aergoClient.getTransactionEitherOperation().commit(transaction).getResult();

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
aergoClient.getAccountEitherOperation().sign(account, transaction).ifPresent(transaction::setSignature);

// commit request
TxHash txHash = aergoClient.getTransactionEitherOperation().commit(transaction).getResult();
```

### send

Commit send transaction. This method automatically fill nonce and sign in a server. Valid only for server managed account. Make sure server managed account is unlocked.
```java
String password = "password";
ServerManagedAccount sender = aergoClient.getAccountEitherOperation().create(password);
AccountAddress recipient = AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

aergoClient.getAccountEitherOperation().unlock(Authentication.of(sender.getAddress(), password));
TxHash txHash = aergoClient.getTransactionEitherOperation().send(sender, recipient, 10L).getResult();
aergoClient.getAccountEitherOperation().lock(Authentication.of(sender.getAddress(), password));
```

This is nonsense.
```java
AergoKey key = new AergoKeyGenerator().create();
Account sender = ClientManagedAccount.of(key);
AccountAddress recipient = AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

// returns false
aergoClient.getAccountEitherOperation().unlock(Authentication.of(sender.getAddress(), password));
```

## ContractEitherOperation

### deploy

Deploy smart contract code.
```java
// result of aergoluac  --payload ${your_contract}.lua
String contractPayload = "${contract_payload}"
ContractDefinition definition =
    new ContractDefinition(() -> contractPayload, 32, "Someone");
ContractTxHash deployTxHash = aergoClient.getContractEitherOperation().deploy(account,
    definition, Fee.of(1L, 1L)).getResult();
```

### getReceipt

Get receipt of smart contract deploy/execute transaction.
```java
ContractTxHash deployTxHash = aergoClient.getContractEitherOperation().deploy(account,
    definition, Fee.of(1L, 1L)).getResult();
ContractTxReceipt definitionReceipt =
    aergoClient.getContractEitherOperation().getReceipt(deployTxHash).getResult();
```
```java
ContractTxHash execTxHash = aergoClient.getContractEitherOperation().execute(account,
    execution, Fee.of(1L, 1L)).getResult();
ContractTxReceipt execReceipt =
    aergoClient.getContractEitherOperation().getReceipt(execTxHash).getResult();
```

### getContractInterface

Get contract abi by contract address.
```java
ContractTxReceipt definitionReceipt =
    aergoClient.getContractEitherOperation().getReceipt(deployTxHash).getResult();
ContractAddress contractAddress = definitionReceipt.getContractAddress();
ContractInterface contractInterface =
    aergoClient.getContractEitherOperation().getContractInterface(contractAddress).getResult();
```

### execute

Execute smart contract invocation.
```java
// define contract execution
ContractFunction executionFunction = contractInterface.findFunction("set").get();
ContractInvocation execution =
    ContractInvocation.of(contractAddress, executionFunction, "key1", "value");
ContractTxHash executionTxHash = aergoClient.getContractEitherOperation().execute(account,
    execution, Fee.of(1L, 1L)).getResult();
```

### query

Query smart contract status with a pre-defined contract function.
```java
ContractFunction queryFunction = contractInterface.findFunction("get").get();
ContractInvocation query = ContractInvocation.of(contractAddress, queryFunction, "key");
ContractResult queryResult = aergoClient.getContractEitherOperation().query(query).getResult();
```