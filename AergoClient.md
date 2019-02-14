# AergoClient

There are 6 type of operations.  

* [AccountOperation](#AccountOperation)
* [KeyStoreOperation](#KeyStoreOperation)
* [BlockOperation](#Blockoperation)
* [BlockchainOperation](#BlockchainOperation)
* [TransactionOperation](#TransactionOperation)
* [ContractOperation](#ContractOperation)

## AccountOperation

AccountOperation provides account-related operations.

### getState

Get state of an account.

```java
AccountAddress accountAddress = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
Account account = new AccountFactory().create(accountAddress);

// with account
AccountState accountState = aergoClient.getAccountOperation().getState(account);

// with address
AccountState accountState = aergoClient.getAccountOperation().getState(accountAddress);
```

### createName

Create an name for account.

```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);
String name = "namenamename";
TxHash createNameTxHash = aergoClient.getAccountOperation().createName(account, name, account.incrementAndGetNonce());
```

### updateName

Update name owner.

```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account owner = new AccountFactory().create(aergoKey);
String name = "namenamename";
TxHash createNameTxHash = aergoClient.getAccountOperation().createName(owner, name, owner.incrementAndGetNonce());

AccountAddress newOwner = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
TxHash updateNameTxHash = aergoClient.getAccountOperation().updateName(owner, name, newOwner, owner.incrementAndGetNonce());
```

### getNameOwner

Get owner of an name.

```java
String name = "namenamename";
AccountAddress ownerAddress = aergoClient.getAccountOperation().getNameOwner(name);
```

### stake

Stake an aergo.

```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);

aergoClient.getAccountOperation().stake(account, Aer.of("100", Unit.AERGO), account.incrementAndGetNonce());
```

### unstake

Unstake an aergo.

```java
aergoClient.getAccountOperation().unstake(account, Aer.of("100", Unit.AERGO), account.incrementAndGetNonce());
```

### getStakingInfo

Lookup staking info of an account.

```java
AccountAddress address = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
StakingInfo stakingInfo = aergoClient.getAccountOperation().getStakingInfo(address);
```

### sign

Sign a transaction.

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
Transaction signed = aergoClient.getAccountOperation().sign(account, rawTransaction);
```

### verify

Verify a transaction if account has signed or not.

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
Transaction signed = aergoClient.getAccountOperation().sign(account, rawTransaction);
boolean verifyResult = aergoClient.getAccountOperation().verify(account, signed);
```

**[⬆ Back to Top](#AergoClient)**

## KeyStoreOperation

KeyStoreOperation provides server keystore related operations.

### list

List addresses which stored in a server keystore.

```java
List<AccountAddress> accounts = aergoClient.getKeyStoreOperation().list();
```

### create

Create an account to the server keystore with password.

```java
String password = "password";
Account created = aergoClient.getKeyStoreOperation().create(password);
```

### lock

Lock an account which stored in server keystore.

```java
String password = "password";
Account created = aergoClient.getKeyStoreOperation().create(password);
Authentication authentication = Authentication.of(created.getAddress(), password);
boolean lockResult aergoClient.getKeyStoreOperation().lock(authentication);
```

### unlock

Unlock an account which stored in server keystore.

```java
String password = "password";
Account created = aergoClient.getKeyStoreOperation().create(password);
Authentication authentication = Authentication.of(created.getAddress(), password);
boolean unlockResult aergoClient.getKeyStoreOperation().unlock(authentication);
```

### importKey

Import an encrypted private key with the encrypt password and new password.

```java
String encryptedPrivateKey = "encrypted_one";
String password = "encrypt_password";
String newPassword = "new_password_to_encrypt";
EncryptedPrivateKey encryptedPrivateKey = EncryptedPrivateKey.of(encryptedPrivateKey);
Account imported = aergoClient.getKeyStoreOperation().importKey(encryptedPrivateKey, password, newPassword);
```

### exportKey

Export an encrypted private key with an authentication.

```java
AccountAddress accountAddress = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
String password = "password";
Authentication authentication = Authentication.of(accountAddress, password);
EncryptedPrivateKey encryptedPrivateKey = aergoClient.getKeyStoreOperation().exportKey(authentication);
String encoded = encryptedPrivateKey.getEncoded();
```

**[⬆ Back to Top](#AergoClient)**

## BlockOperation

BlockOperation provides block-related operations.

### getBlockHeader

By block hash.

```java
BlockHash hash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
BlockHeader blockHeader = aergoClient.getBlockOperation().getBlockHeader(hash);
```

By block height.

```java
long height = 100L;
BlockHeader blockHeader = aergoClient.getBlockOperation().getBlockHeader(height);
```

### listBlockHeaders

`listBlockHeaders` operation is to get block headers in backward.

By hash and count.

```java
BlockHash hash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
List<BlockHeader> blockHeaders = aergoClient.getBlockOperation().listBlockHeaders(hash, 10);
```

By height and count.

```java
long height = 100L;
List<BlockHeader> blockHeaders = aergoClient.getBlockOperation().listBlockHeaders(height, 10);
```

### getBlock

By block hash.

```java
BlockHash hash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Block block = aergoClient.getBlockOperation().getBlock(hash);
```

By block height.

```java
long height = 10L;
Block block = aergoClient.getBlockOperation().getBlock(height);
```

**[⬆ Back to Top](#AergoClient)**

## BlockchainOperation

BlockchainOperation provides blockchain-related operations.

### getBlockchainStatus

Get blockchain status.

```java
BlockchainStatus blockchainStatus = aergoClient.getBlockchainOperation().getBlockchainStatus();
```

### getChainInfo

Get chain info.

```java
ChainInfo chainInfo = aergoClient.getBlockchainOperation().getChainInfo();
```

### listPeers

Get blockchain peers of currently connected node.

```java
List<Peer> peers = aergoClient.getBlockchainOperation().listPeers();
```

### listPeerMetrics

Get peer metrics of currently connected node.

```java
List<PeerMetric> peerMetrics = aergoClient.getBlockchainOperation().listPeerMetrics();
```

### getNodeStatus

Get status of currently connected node.

```java
NodeStatus nodeStatus = aergoClient.getBlockchainOperation().getNodeStatus();
```

### vote

Vote to a peer.

```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);
PeerId peerId = new PeerId("16Uiu2HAmV6iVGuN31sZTz2GDicFPpBr6eaHn1mVM499BGwSBf6Nb");
TxHash voteTxHash = aergoClient.getBlockchainOperation().vote(account, peerId, account.incrementAndGetNonce());
```

### listElectedBlockProducers

Get currently elected _N_ block producers from the top voted.

```java
List<BlockProducer> blockProducers = aergoClient.getBlockchainOperation().listElectedBlockProducers(23);
```

### listVotesOf

Get votes which account votes for.

```java
AccountAddress accountAddress = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
List<VotingInfo> voteInfos = aergoClient.getBlockchainOperation().listVotesOf(accountAddress);
```

**[⬆ Back to Top](#AergoClient)**

## TransactionOperation

TransactionOperation provides transaction-related operations

### getTransaction

Get transaction by hash

```java
TxHash txHash = TxHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Transaction queried = aergoClient.getTransactionOperation().getTransaction(txHash);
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
Transaction signed = aergoClient.getAccountOperation().sign(account, rawTransaction);
TxHash txHash = aergoClient.getTransactionOperation().commit(signed);
```

### send

Commit send transaction. This method automatically fill nonce and sign in a server. This method is only applied for an account stored in server keystore.

```java
String password = "password";
Account account = aergoClient.getKeyStoreOperation().create(password);
aergoClient.getKeyStoreOperation().unlock(Authentication.of(account.getAddress(), password));

AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
TxHash txHash = aergoClient.getTransactionOperation().send(account.getAddress(), recipient, Aer.of("2", Unit.AERGO));
```

**[⬆ Back to Top](#AergoClient)**

## ContractOperation

### deploy

Deploy smart contract code.

```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);
String encodedContract = "encoded_contract";
ContractDefinition contractDefinition = ContractDefinition.newBuilder()
    .encodedContract(encodedContract)
    .build();
ContractTxHash deployTxHash = aergoClient.getContractOperation().deploy(account, contractDefinition,
      account.incrementAndGetNonce(), Fee.getDefaultFee());
```

### getReceipt

Get receipt of smart contract deploy/execute transaction.

```java
ContractTxHash deployTxHash = aergoClient.getContractOperation().deploy(account, contractDefinition,
      account.incrementAndGetNonce(), Fee.getDefaultFee());
ContractTxReceipt receipt = aergoClient.getContractOperation().getReceipt(deployTxHash);
```

### getContractInterface

Get contract abi by contract address.

```java
ContractTxHash deployTxHash = aergoClient.getContractOperation().deploy(account, contractDefinition,
      account.incrementAndGetNonce(), Fee.getDefaultFee());
ContractTxReceipt receipt = aergoClient.getContractOperation().getReceipt(deployTxHash);
ContractInterface contractInterface = aergoClient.getContractOperation().getContractInterface(receipt.getContractAddress());
```

### execute

Execute smart contract invocation.

```java
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);

ContractAddress contractAddress = ContractAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
ContractInterface contractInterface = aergoClient.getContractOperation().getContractInterface(contractAddress);
ContractInvocation execute = contractInterface.newInvocationBuilder()
    .function("set")
    .args(1, 2, 3)
    .build();
ContractTxHash executeTxHash = aergoClient.getContractOperation().execute(account, execute, account.incrementAndGetNonce(), Fee.getDefaultFee());
```

### query

Query smart contract status with a pre-defined contract function.

```java
ContractAddress contractAddress = ContractAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
ContractInterface contractInterface = aergoClient.getContractOperation().getContractInterface(contractAddress);
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function("get")
    .args("key")
    .build();
ContractResult result = aergoClient.getContractOperation().query(query);
```

**[⬆ Back to Top](#AergoClient)**