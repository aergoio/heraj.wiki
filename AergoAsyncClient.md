# AergoAsyncClient

AergoAsyncClient is a error handling client with context. It use [ResultOrErrorFuture](https://github.com/aergoio/heraj/wiki/ResultOrErrorFuture) data structure.
```java
AergoAsyncClient aergoClient = new AergoClientBuilder()
        .addStrategy(new NettyConnectStrategy("localhost:7845"))
        .addStrategy(new SimpleTimeoutStrategy(10000L))
        .buildAsync();
```

There are 5 type of operations.  
* [AccountAsyncOperation](#AccountAsyncOperation)
* [BlockAsyncOperation](#BlockAsyncOperation)
* [BlockchainAsyncOperation](#BlockchainAsyncOperation)
* [TransactionAsyncOperation](#TransactionAsyncOperation)
* [ContractAsyncOperation](#ContractAsyncOperation)

## AccountAsyncOperation

AccountAsyncOperation provides account-related operations with error handling.

### list

List addresses.
```java
ResultOrErrorFuture<List<AccountAddress>> listFuture = aergoClient.getAccountAsyncOperation();
List<AccountAddress> addresses = listFuture.get().getResult();
```

### getState

Get state of an account.  
```java
ResultOrErrorFuture<Account> accountFuture = aergoClient.getAccountAsyncOperation().create("password");
Account account = accountFuture.get().getResult();
ResultOrErrorFuture<AccountState> stateFuture = aergoClient.getAccountAsyncOperation().getState(account);
AccountState accountState = stateFuture.get().getResult();
```

We can get state with account address.
```java
ResultOrErrorFuture<Account> accountFuture = aergoClient.getAccountAsyncOperation().create("password");
Account account = accountFuture.get().getResult();
ResultOrErrorFuture<AccountState> stateFuture = aergoClient.getAccountAsyncOperation().getState(account);
AccountState accountState = stateFuture.get().getResult();
```

### lock

Lock a server managed account.
```java
ResultOrErrorFuture<Account> accountFuture = aergoClient.getAccountAsyncOperation().create("password");
Account account = accountFuture.get().getResult();

ResultOrErrorFuture<Boolean> lockFuture = aergoClient.getAccountAsyncOperation().lock(Authentication.of(account.getAddress(), "password");
// returns true
boolean lockResult = lockFuture.get().getResult();
```

This methods has no meaning when account is not stored in a server.
```java
AergoKey key = new AergoKeyGenerator().create();
Account account = ClientManagedAccount.of(key);

ResultOrErrorFuture<Boolean> lockFuture = aergoClient.getAccountAsyncOperation().lock(Authentication.of(account.getAddress(), "password");
// false since an address corresponding to key is not stored in a server
boolean lockResult = lockFuture.get().getResult();
```

### unlock

Unlock a server managed account.
```java
ResultOrErrorFuture<Account> accountFuture = aergoClient.getAccountAsyncOperation().create("password");
Account account = accountFuture.get().getResult();

ResultOrErrorFuture<Boolean> unlockFuture = aergoClient.getAccountAsyncOperation().unlock(Authentication.of(account.getAddress(), "password");
// returns true
boolean unlockResult = unlockFuture.get().getResult();
```

This methods has no meaning when account is not stored in server.
```java
AergoKey key = new AergoKeyGenerator().create();
Account account = ClientManagedAccount.of(key).get().getResult();

ResultOrErrorFuture<Boolean> unlockFuture = aergoClient.getAccountAsyncOperation().unlock(Authentication.of(account.getAddress(), "password");
// false since an address corresponding to key is not stored in a server
boolean unlockResult = unlockFuture.get().getResult();
```

### sign

Sign a transaction.
```java
Transaction transaction = new Transaction();
ResultOrErrorFuture<Boolean> future = aergoClient.getAccountAsyncOperation().sign(account, transaction).ifPresent(transaction::setSignature);
future.get();
```

### verify

Verify a transaction if account has signed or not.
```java
Transaction transaction = new Transaction();

ResultOrErrorFuture<Boolean> verifyFuture = aergoClient.getAccountAsyncOperation().verify(account, transaction);
// true
boolean verifyResult = verifyFuture.get().getResult();
```

```java
Transaction transaction = new Transaction();
aergoClient.getAccountAsyncOperation().sign(account, transaction).ifPresent(transaction::setSignature).get();

ResultOrErrorFuture<Boolean> verifyFuture = aergoClient.getAccountAsyncOperation().verify(account, transaction);
// false
boolean verifyResult = verifyFuture.get().getResult();
```

### exportKey

Export an encrypted private key with an key which passed by argument. This method has no meaning on client managed account.
```java
ResultOrErrorFuture<Account> accountFuture = aergoClient.getAccountAsyncOperation().create("password");
Account account = accountFuture.get().getResult();
ResultOrErrorFuture<EncryptedPrivateKey> keyFuture = aergoClient.getAccountAsyncOperation()
    .exportKey(Authentication.of(account.getAddress(), "password"));
EncryptedPrivateKey encryptedPrivateKey = keyFuture.get().getResult();
```

### importKey

Import an encrypted private key.
```java
AergoKey key = new AergoKeyGenerator().create();
EncryptedPrivateKey encryptedPrivateKey = key.getEncryptedPrivateKey("password");
ResultOrErrorFuture<ServerManagedAccount> importFuture = aergoClient.getAccountAsyncOperation().importKey(encryptedPrivateKey, "password");
ServerManagedAccount imported = importFuture.get().getResult();
```

```java
String encoded = "${encrypted_privatekey}"
EncryptedPrivateKey encryptedPrivateKey = EncryptedPrivateKey.of(() -> encoded);
ResultOrErrorFuture<ServerManagedAccount> importFuture = aergoClient.getAccountAsyncOperation().importKey(encryptedPrivateKey, "password");
ServerManagedAccount imported = importFuture.get().getResult();
```

## BlockAsyncOperation

BlockAsyncOperation provides block-related operations with error handling.

### getBlock

By block hash.
```java
BlockHash hash = BlockHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
ResultOrErrorFuture<Block> blockFuture = aergoClient.getBlockAsyncOperation().getBlock(hash);
Block block = blockFuture.get().getResult();
```
By block height.
```java
long height = 10L;
ResultOrErrorFuture<Block> blockFuture = aergoClient.getBlockAsyncOperation().getBlock(height);
Block block = blockFuture.get().getResult();
```

### listBlockHeaders

`listBlockHeaders` operation do getting block header backward.  
By hash and count.
```java
BlockHash hash = BlockHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
ResultOrErrorFuture<List<BlockHeader>> blockHeaderFuture = aergoClient.getBlockAsyncOperation().listBlockHeaders(hash, 10);
List<BlockHeader> blockHeaders = blockHeaderFuture.get().getResult();
```

By height and count.
```java
long height = 100L;
ResultOrErrorFuture<List<BlockHeader>> blockHeaderFuture = aergoClient.getBlockAsyncOperation().listBlockHeaders(height, 10);
List<BlockHeader> blockHeaders = blockHeaderFuture.get().getResult();
```

## BlockchainAsyncOperation

BlockchainAsyncOperation provides blockchain-related operations with error handling.

### getBlockchainStatus

Get blockchain status.
```java
ResultOrErrorFuture<BlockchainStatus> statusFuture = aergoClient.getBlockchainAsyncOperation().getBlockchainStatus();
BlockchainStatus status = statusFuture.get().getResult();
```

### listPeers

Get blockchain peers.
```java
ResultOrErrorFuture<List<Peer>> peersFuture = aergoClient.getBlockchainAsyncOperation().listPeers();
List<Peer> peers = peersFuture.get().getResult();
```

### getNodeStatus

Get status of current connected node.
```java
ResultOrErrorFuture<NodeStatus> statusFuture = aergoClient.getBlockchainAsyncOperation().getNodeStatus();
NodeStatus nodeStatus = statusFuture.get().getResult();
```

## TransactionAsyncOperation

TransactionAsyncOperation provides transaction-related operations with error handling.

### getTransaction

Get transaction by hash.
```java
TxHash txHash = TxHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
ResultOrErrorFuture<Transaction> txFuture = aergoClient.getTransactionAsyncOperation().getTransaction(txHash);
Transaction queried = txFuture.get().getResult();
```

If a transaction is not confirmed yet, `transaction.isConfirmed()` returns false;
```java
// not confirmed tx hash
TxHash txHash = TxHash.of(() -> "EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");

ResultOrErrorFuture<Transaction> txFuture = aergoClient.getTransactionAsyncOperation().getTransaction(txHash);
// return false
Transaction queried = txFuture.get().getResult();
```

### commit

Commit transaction.
```java
Transaction transaction = new Transaction();
transaction.setNonce(account.nextNonce());
transaction.setAmount(1L);
transaction.setSender(account);
...

TxHash txHash = aergoClient.getTransactionAsyncOperation().commit(transaction).get().getResult();
```

### send

Commit send transaction. This method automatically fill nonce and sign in a server. Valid only for server managed account. Make sure server managed account is unlocked.
```java
ResultOrErrorFuture<Account> accountFuture = aergoClient.getAccountAsyncOperation().create(password);
ServerManagedAccount sender = accountFuture.get().getResult();
AccountAddress recipient = AccountAddress.of(() -> "AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

...

// assume a sender is unlocked
ResultOrErrorFuture<TxHash> sendFuture =  aergoClient.getTransactionAsyncOperation().send(sender, recipient, 10L)
TxHash txHash = sendFuture.get().getResult();
```

## ContractAsyncOperation

### deploy

Deploy smart contract code.
```java
// result of aergoluac  --payload ${your_contract}.lua
String contractPayload = "${contract_payload}"
ContractDefinition definition =
    new ContractDefinition(() -> contractPayload, 32, "Someone");
ContractTxHash deployTxHash = aergoClient.getContractAsyncOperation().deploy(account,
    definition, Fee.of(1L, 1L)).get().getResult();
```

### getReceipt

Get receipt of smart contract deploy/execute transaction.
```java
ContractTxHash deployTxHash = aergoClient.getContractAsyncOperation().deploy(account,
    definition, Fee.of(1L, 1L)).get().getResult();
ContractTxReceipt definitionReceipt =
    aergoClient.getContractAsyncOperation().getReceipt(deployTxHash).get().getResult();
```
```java
ContractTxHash execTxHash = aergoClient.getContractAsyncOperation().execute(account,
    execution, Fee.of(1L, 1L)).get().getResult();
ContractTxReceipt execReceipt =
    aergoClient.getContractAsyncOperation().getReceipt(execTxHash).get().getResult();
```

### getContractInterface

Get contract abi by contract address.
```java
ContractTxReceipt definitionReceipt =
    aergoClient.getContractAsyncOperation().getReceipt(deployTxHash).get().getResult();
ContractAddress contractAddress = definitionReceipt.getContractAddress();
ContractInterface contractInterface =
    aergoClient.getContractAsyncOperation().getContractInterface(contractAddress).get().getResult();
```

### execute

Execute smart contract invocation.
```java
// define contract execution
ContractFunction executionFunction = contractInterface.findFunction("set").get();
ContractInvocation execution =
    ContractInvocation.of(contractAddress, executionFunction, "key1", "value");
ContractTxHash executionTxHash = aergoClient.getContractAsyncOperation().execute(account,
    execution, Fee.of(1L, 1L)).get().getResult();
```

### query

Query smart contract status with a pre-defined contract function.
```java
ContractFunction queryFunction = contractInterface.findFunction("get").get();
ContractInvocation query = ContractInvocation.of(contractAddress, queryFunction, "key");
ContractResult queryResult = aergoClient.getContractAsyncOperation().query(query).get().getResult();
```