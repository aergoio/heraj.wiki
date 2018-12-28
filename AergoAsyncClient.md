# AergoAsyncClient

AergoAsyncClient is a error handling client with context. It use [ResultOrErrorFuture](https://github.com/aergoio/heraj/wiki/ResultOrErrorFuture) data structure.  
There are 6 type of operations.  
* [AccountAsyncOperation](#AccountAsyncOperation)
* [KeyStoreAsyncOperation](#KeyStoreAsyncOperation)
* [BlockAsyncOperation](#Blockoperation)
* [BlockchainAsyncOperation](#BlockchainAsyncOperation)
* [TransactionAsyncOperation](#TransactionAsyncOperation)
* [ContractAsyncOperation](#ContractAsyncOperation)


## AccountAsyncOperation

AccountAsyncOperation provides account-related operations.

### getState

Get state of an account
```java
// with account
AccountAddress accountAddress = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
Account account = new AccountFactory().create(accountAddress);
AccountState accountState = aergoAsyncClient.getAccountAsyncOperation().getState(account).get.getResult();

// with address
AccountState accountState = aergoAsyncClient.getAccountAsyncOperation().getState(accountAddress).get.getResult();
```

### createName

Create an name for account
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);
String name = "namenamename";
TxHash createNameTxHash = aergoAsyncClient.getAccountAsyncOperation().createName(account, name, account.incrementAndGetNonce()).get.getResult();
```

### updateName

Update name owner
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account owner = new AccountFactory().create(aergoKey);
String name = "namenamename";
TxHash createNameTxHash = aergoAsyncClient.getAccountAsyncOperation().createName(owner, name, owner.incrementAndGetNonce()).get.getResult();

AccountAddress newOwner = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
TxHash updateNameTxHash = aergoAsyncClient.getAccountAsyncOperation().updateName(owner, name, newOwner, owner.incrementAndGetNonce()).get.getResult();
```

### getNameOwner

Get owner of an name
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account owner = new AccountFactory().create(aergoKey);
String name = "namenamename";
TxHash createNameTxHash = aergoAsyncClient.getAccountAsyncOperation().createName(owner, name, owner.incrementAndGetNonce()).get.getResult();
AccountAddress ownerAddress = aergoAsyncClient.getAccountAsyncOperation().getNameOwner(name).get.getResult();
```

### sign

Sign a transaction
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);
AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
RawTransaction rawTransaction = RawTransaction.newBuilder()
    .from(account)
    .to(recipient)
    .amount(Aer.of("2", Unit.AERGO))
    .nonce(account.incrementAndGetNonce())
    .build();
Transaction signed = aergoAsyncClient.getAccountAsyncOperation().sign(account, rawTransaction).get.getResult();
```

### verify

Verify a transaction if account has signed or not
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);
AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
RawTransaction rawTransaction = RawTransaction.newBuilder()
    .from(account)
    .to(recipient)
    .amount(Aer.of("2", Unit.AERGO))
    .nonce(account.incrementAndGetNonce())
    .build();
Transaction signed = aergoAsyncClient.getAccountAsyncOperation().sign(account, rawTransaction).get.getResult();
boolean verifyResult = aergoAsyncClient.getAccountAsyncOperation().verify(account, signed).get.getResult();
```


## KeyStoreAsyncOperation

KeyStoreAsyncOperation provides server keystore related operations

### list

List addresses which stored in a server keystore
```java
List<AccountAddress> accounts = aergoAsyncClient.getKeyStoreAsyncOperation().list().get.getResult();
```

### create

Create an account to the server keystore with password
```java
String password = "password";
Account created = aergoAsyncClient.getKeyStoreAsyncOperation().create(password).get.getResult();
```

### lock

Lock an account which stored in server keystore
```java
String password = "password";
Account created = aergoAsyncClient.getKeyStoreAsyncOperation().create(password).get.getResult();
Authentication authentication = Authentication.of(created.getAddress(), password);
aergoAsyncClient.getKeyStoreAsyncOperation().unlock(authentication).get.getResult();
```

### unlock

Unlock an account which stored in server keystore
```java
String password = "password";
Account created = aergoAsyncClient.getKeyStoreAsyncOperation().create(password).get.getResult();
Authentication authentication = Authentication.of(created.getAddress(), password);
aergoAsyncClient.getKeyStoreAsyncOperation().unlock(authentication).get.getResult();
```

### importKey

Import an encrypted private key with the encrypt password and new password
```java
String encryptedPrivateKey = "encrypted_one";
String password = "encrypt_password";
String newPassword = "new_password_to_encrypt";
EncryptedPrivateKey encryptedPrivateKey = EncryptedPrivateKey.of(encryptedPrivateKey);
Account imported = aergoAsyncClient.getKeyStoreAsyncOperation().importKey(encryptedPrivateKey, password, newPassword).get.getResult();
```

### exportKey

Export an encrypted private key with an authentication
```java
AccountAddress accountAddress = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
String password = "password";
Authentication authentication = Authentication.of(accountAddress, password);
EncryptedPrivateKey encryptedPrivateKey = aergoAsyncClient.getKeyStoreAsyncOperation().exportKey(authentication).get.getResult();
String encoded = encryptedPrivateKey.getEncoded();
```


## BlockAsyncOperation

BlockAsyncOperation provides block-related operations

### getBlock

By block hash
```java
BlockHash hash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Block block = aergoAsyncClient.getBlockAsyncOperation().getBlock(hash).get.getResult();
```

By block height
```java
long height = 10L;
Block block = aergoAsyncClient.getBlockAsyncOperation().getBlock(height).get.getResult();
```

### listBlockHeaders

`listBlockHeaders` operation do getting block header backward.  
By hash and count
```java
BlockHash hash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
List<BlockHeader> blockHeaders = aergoAsyncClient.getBlockAsyncOperation().listBlockHeaders(hash, 10).get.getResult();
```

By height and count
```java
long height = 100L;
List<BlockHeader> blockHeaders = aergoAsyncClient.getBlockAsyncOperation().listBlockHeaders(height, 10).get.getResult();
```


## BlockchainAsyncOperation

BlockchainAsyncOperation provides blockchain-related operations

### getBlockchainStatus

Get blockchain status
```java
BlockchainStatus status = aergoAsyncClient.getBlockchainAsyncOperation().getBlockchainStatus().get.getResult();
```

### listPeers

Get blockchain peers of currently connected node
```java
List<Peer> peers = aergoAsyncClient.getBlockchainAsyncOperation().listPeers().get.getResult();
```

### listPeerMetrics

Get peer metrics of currently connected node
```java
List<PeerMetric> peerMetrics = aergoAsyncClient.getBlockchainAsyncOperation().listPeerMetrics().get.getResult();
```

### getNodeStatus

Get status of currently connected node
```java
NodeStatus nodeStatus = aergoAsyncClient.getBlockchainAsyncOperation().getNodeStatus().get.getResult();
```


## TransactionAsyncOperation

TransactionAsyncOperation provides transaction-related operations

### getTransaction

Get transaction by hash
```java
TxHash txHash = TxHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Transaction queried = aergoAsyncClient.getTransactionAsyncOperation().getTransaction(txHash).get.getResult();
```

### commit

Commit transaction.
```java
Account account = new AccountFactory().create(aergokKey);
AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
RawTransaction rawTransaction = RawTransaction.newBuilder()
    .from(account)
    .to(recipient)
    .amount(Aer.of("2", Unit.AERGO))
    .nonce(account.incrementAndGetNonce())
    .build();
Transaction signed = aergoAsyncClient.getAccountAsyncOperation().sign(account, rawTransaction).get.getResult();
TxHash txHash = aergoAsyncClient.getTransactionAsyncOperation().commit(signed).get.getResult();
```

### send

Commit send transaction. This method automatically fill nonce and sign in a server. This method is only applied for an account stored in server keystore.
```java
String password = "password";
Account account = aergoAsyncClient.getKeyStoreAsyncOperation().create(password).get.getResult();
aergoAsyncClient.getKeyStoreAsyncOperation().unlock(Authentication.of(account.getAddress(), password)).get.getResult();

AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
TxHash txHash = aergoAsyncClient.getTransactionAsyncOperation().send(account.getAddress(), recipient, Aer.of("2", Unit.AERGO)).get.getResult();
```


## ContractAsyncOperation

### deploy

Deploy smart contract code.
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);
String encodedContract = "encoded_contract";
ContractDefinition contractDefinition = ContractDefinition.newBuilder()
    .encodedContract(encodedContract)
    .build();
ContractTxHash deployTxHash = aergoAsyncClient.getContractAsyncOperation().deploy(account, contractDefinition,
      account.incrementAndGetNonce(), Fee.getDefaultFee()).get.getResult();
```

### getReceipt

Get receipt of smart contract deploy/execute transaction.
```java
ContractTxHash deployTxHash = aergoAsyncClient.getContractAsyncOperation().deploy(account, contractDefinition,
      account.incrementAndGetNonce(), Fee.getDefaultFee()).get.getResult();
ContractTxReceipt receipt = aergoAsyncClient.getContractAsyncOperation().getReceipt(deployTxHash).get.getResult();
```

### getContractInterface

Get contract abi by contract address.
```java
ContractTxHash deployTxHash = aergoAsyncClient.getContractAsyncOperation().deploy(account, contractDefinition,
      account.incrementAndGetNonce(), Fee.getDefaultFee()).get.getResult();
ContractTxReceipt receipt = aergoAsyncClient.getContractAsyncOperation().getReceipt(deployTxHash).get.getResult();
ContractInterface contractInterface = aergoAsyncClient.getContractAsyncOperation().getContractInterface(receipt.getContractAddress()).get.getResult();
```

### execute

Execute smart contract invocation.
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);

ContractAddress contractAddress = ContractAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
ContractInterface contractInterface = aergoAsyncClient.getContractAsyncOperation().getContractInterface(contractAddress).get.getResult();
ContractInvocation execute = contractInterface.newInvocationBuilder()
    .function("set")
    .args(1, 2, 3)
    .build().get.getResult();
ContractTxHash executeTxHash = aergoAsyncClient.getContractAsyncOperation().execute(account, execute, account.incrementAndGetNonce(), Fee.getDefaultFee()).get.getResult();
```

### query

Query smart contract status with a pre-defined contract function.
```java
ContractAddress contractAddress = ContractAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
ContractInterface contractInterface = aergoAsyncClient.getContractAsyncOperation().getContractInterface(contractAddress).get.getResult();
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function("get")
    .args("key")
    .build();
ContractResult result = aergoAsyncClient.getContractAsyncOperation().query(query).get.getResult();
```