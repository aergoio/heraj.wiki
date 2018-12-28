# AergoEitherClient

AergoEitherClient is a error handling client with context. It use [ResultOrError](https://github.com/aergoio/heraj/wiki/ResultOrError) data structure.  
There are 6 type of operations.  
* [AccountEitherOperation](#AccountEitherOperation)
* [KeyStoreEitherOperation](#KeyStoreEitherOperation)
* [BlockEitherOperation](#Blockoperation)
* [BlockchainEitherOperation](#BlockchainEitherOperation)
* [TransactionEitherOperation](#TransactionEitherOperation)
* [ContractEitherOperation](#ContractEitherOperation)


## AccountEitherOperation

AccountEitherOperation provides account-related operations.

### getState

Get state of an account
```java
// with account
AccountAddress accountAddress = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
Account account = new AccountFactory().create(accountAddress);
AccountState accountState = aergoEitherClient.getAccountEitherOperation().getState(account).getResult();

// with address
AccountState accountState = aergoEitherClient.getAccountEitherOperation().getState(accountAddress).getResult();
```

### createName

Create an name for account
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);
String name = "namenamename";
TxHash createNameTxHash = aergoEitherClient.getAccountEitherOperation().createName(account, name, account.incrementAndGetNonce()).getResult();
```

### updateName

Update name owner
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account owner = new AccountFactory().create(aergoKey);
String name = "namenamename";
TxHash createNameTxHash = aergoEitherClient.getAccountEitherOperation().createName(owner, name, owner.incrementAndGetNonce()).getResult();

AccountAddress newOwner = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
TxHash updateNameTxHash = aergoEitherClient.getAccountEitherOperation().updateName(owner, name, newOwner, owner.incrementAndGetNonce()).getResult();
```

### getNameOwner

Get owner of an name
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account owner = new AccountFactory().create(aergoKey);
String name = "namenamename";
TxHash createNameTxHash = aergoEitherClient.getAccountEitherOperation().createName(owner, name, owner.incrementAndGetNonce()).getResult();
AccountAddress ownerAddress = aergoEitherClient.getAccountEitherOperation().getNameOwner(name).getResult();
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
Transaction signed = aergoEitherClient.getAccountEitherOperation().sign(account, rawTransaction).getResult();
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
Transaction signed = aergoEitherClient.getAccountEitherOperation().sign(account, rawTransaction).getResult();
boolean verifyResult = aergoEitherClient.getAccountEitherOperation().verify(account, signed).getResult();
```


## KeyStoreEitherOperation

KeyStoreEitherOperation provides server keystore related operations

### list

List addresses which stored in a server keystore
```java
List<AccountAddress> accounts = aergoEitherClient.getKeyStoreEitherOperation().list().getResult();
```

### create

Create an account to the server keystore with password
```java
String password = "password";
Account created = aergoEitherClient.getKeyStoreEitherOperation().create(password).getResult();
```

### lock

Lock an account which stored in server keystore
```java
String password = "password";
Account created = aergoEitherClient.getKeyStoreEitherOperation().create(password).getResult();
Authentication authentication = Authentication.of(created.getAddress(), password);
aergoEitherClient.getKeyStoreEitherOperation().unlock(authentication).getResult();
```

### unlock

Unlock an account which stored in server keystore
```java
String password = "password";
Account created = aergoEitherClient.getKeyStoreEitherOperation().create(password).getResult();
Authentication authentication = Authentication.of(created.getAddress(), password);
aergoEitherClient.getKeyStoreEitherOperation().unlock(authentication).getResult();
```

### importKey

Import an encrypted private key with the encrypt password and new password
```java
String encryptedPrivateKey = "encrypted_one";
String password = "encrypt_password";
String newPassword = "new_password_to_encrypt";
EncryptedPrivateKey encryptedPrivateKey = EncryptedPrivateKey.of(encryptedPrivateKey);
Account imported = aergoEitherClient.getKeyStoreEitherOperation().importKey(encryptedPrivateKey, password, newPassword).getResult();
```

### exportKey

Export an encrypted private key with an authentication
```java
AccountAddress accountAddress = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
String password = "password";
Authentication authentication = Authentication.of(accountAddress, password);
EncryptedPrivateKey encryptedPrivateKey = aergoEitherClient.getKeyStoreEitherOperation().exportKey(authentication).getResult();
String encoded = encryptedPrivateKey.getEncoded();
```


## BlockEitherOperation

BlockEitherOperation provides block-related operations

### getBlock

By block hash
```java
BlockHash hash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Block block = aergoEitherClient.getBlockEitherOperation().getBlock(hash).getResult();
```

By block height
```java
long height = 10L;
Block block = aergoEitherClient.getBlockEitherOperation().getBlock(height).getResult();
```

### listBlockHeaders

`listBlockHeaders` operation do getting block header backward.  
By hash and count
```java
BlockHash hash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
List<BlockHeader> blockHeaders = aergoEitherClient.getBlockEitherOperation().listBlockHeaders(hash, 10).getResult();
```

By height and count
```java
long height = 100L;
List<BlockHeader> blockHeaders = aergoEitherClient.getBlockEitherOperation().listBlockHeaders(height, 10).getResult();
```


## BlockchainEitherOperation

BlockchainEitherOperation provides blockchain-related operations

### getBlockchainStatus

Get blockchain status
```java
BlockchainStatus status = aergoEitherClient.getBlockchainEitherOperation().getBlockchainStatus().getResult();
```

### listPeers

Get blockchain peers of currently connected node
```java
List<Peer> peers = aergoEitherClient.getBlockchainEitherOperation().listPeers().getResult();
```

### listPeerMetrics

Get peer metrics of currently connected node
```java
List<PeerMetric> peerMetrics = aergoEitherClient.getBlockchainEitherOperation().listPeerMetrics().getResult();
```

### getNodeStatus

Get status of currently connected node
```java
NodeStatus nodeStatus = aergoEitherClient.getBlockchainEitherOperation().getNodeStatus().getResult();
```


## TransactionEitherOperation

TransactionEitherOperation provides transaction-related operations

### getTransaction

Get transaction by hash
```java
TxHash txHash = TxHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Transaction queried = aergoEitherClient.getTransactionEitherOperation().getTransaction(txHash).getResult();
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
Transaction signed = aergoEitherClient.getAccountEitherOperation().sign(account, rawTransaction).getResult();
TxHash txHash = aergoEitherClient.getTransactionEitherOperation().commit(signed).getResult();
```

### send

Commit send transaction. This method automatically fill nonce and sign in a server. This method is only applied for an account stored in server keystore.
```java
String password = "password";
Account account = aergoEitherClient.getKeyStoreEitherOperation().create(password).getResult();
aergoEitherClient.getKeyStoreEitherOperation().unlock(Authentication.of(account.getAddress(), password)).getResult();

AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
TxHash txHash = aergoEitherClient.getTransactionEitherOperation().send(account.getAddress(), recipient, Aer.of("2", Unit.AERGO)).getResult();
```


## ContractEitherOperation

### deploy

Deploy smart contract code.
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);
String encodedContract = "encoded_contract";
ContractDefinition contractDefinition = ContractDefinition.newBuilder()
    .encodedContract(encodedContract)
    .build();
ContractTxHash deployTxHash = aergoEitherClient.getContractEitherOperation().deploy(account, contractDefinition,
      account.incrementAndGetNonce(), Fee.getDefaultFee()).getResult();
```

### getReceipt

Get receipt of smart contract deploy/execute transaction.
```java
ContractTxHash deployTxHash = aergoEitherClient.getContractEitherOperation().deploy(account, contractDefinition,
      account.incrementAndGetNonce(), Fee.getDefaultFee()).getResult();
ContractTxReceipt receipt = aergoEitherClient.getContractEitherOperation().getReceipt(deployTxHash).getResult();
```

### getContractInterface

Get contract abi by contract address.
```java
ContractTxHash deployTxHash = aergoEitherClient.getContractEitherOperation().deploy(account, contractDefinition,
      account.incrementAndGetNonce(), Fee.getDefaultFee()).getResult();
ContractTxReceipt receipt = aergoEitherClient.getContractEitherOperation().getReceipt(deployTxHash).getResult();
ContractInterface contractInterface = aergoEitherClient.getContractEitherOperation().getContractInterface(receipt.getContractAddress()).getResult();
```

### execute

Execute smart contract invocation.
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);

ContractAddress contractAddress = ContractAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
ContractInterface contractInterface = aergoEitherClient.getContractEitherOperation().getContractInterface(contractAddress).getResult();
ContractInvocation execute = contractInterface.newInvocationBuilder()
    .function("set")
    .args(1, 2, 3)
    .build().getResult();
ContractTxHash executeTxHash = aergoEitherClient.getContractEitherOperation().execute(account, execute, account.incrementAndGetNonce(), Fee.getDefaultFee()).getResult();
```

### query

Query smart contract status with a pre-defined contract function.
```java
ContractAddress contractAddress = ContractAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
ContractInterface contractInterface = aergoEitherClient.getContractEitherOperation().getContractInterface(contractAddress).getResult();
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function("get")
    .args("key")
    .build();
ContractResult result = aergoEitherClient.getContractEitherOperation().query(query).getResult();
```