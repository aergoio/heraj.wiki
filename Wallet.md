Wallet function consist of
1. Lookup (eg. getState, getBestBlock, etc..)
2. Account nonce manager
3. with interaction with keystore

# Lookup

### getAccountState

Get state of account
```java
AccountAddress accountAddress = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
Account account = new AccontFactory().create(accountAddress);
AccountState accountState = wallet.getAccountState();
```

Get state of account address
```java
AccountAddress accountAddress = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
AccountState accountState = wallet.getAccountState();
```

### getNameOwner

Get owner of an name
```java
String name = "nametesttest";
AccountAddress owner = wallet.getNameOwner(name);
```

### listServerKeyStoreAccounts

Show account list stored in a server keystore.
```java
List<AccountAddress> accounts = wallet.listServerKeyStoreAccounts();
```

### getBestBlockHash

Get best block hash of blockchain.
```java
BlockHash bestBlockHash = wallet.getBestBlockHash();
```

### getBestBlockHeight

Get best block height of blockchain.
```java
long bestBlockHeight = wallet.getBestBlockHeight();
```

### listNodePeers

Get peer of currently connected node.
```java
List<Peer> peers = wallet.listNodePeers();
```

### listPeerMetrics

Get metric of peers of currently connected node.
```java
List<PeerMetric> peerMetrics = wallet.listPeerMetrics();
```

### getNodeStatus

Get status currently connected node.
```java
NodeStatus nodeStatus = wallet.getNodeStatus();
```

### getBlock

Get block by hash
```java
BlockHash blockHash = BlockHash.of("BzAr2GQhoWv9NdpxAjEhBZAEjfsszgo7WEY3HzUWXYHX");
Block block = wallet.getBlock(blockHash);
```

Get block by height
```java
long height = 15000;
Block block = wallet.getBlock(height);
```

### listBlockHeaders

Get block headers by hash in backward.
```java
BlockHash blockHash = BlockHash.of("BzAr2GQhoWv9NdpxAjEhBZAEjfsszgo7WEY3HzUWXYHX");
List<BlockHeader> blockHeaders = wallet.listBlockHeaders(blockHash, 10);
```

Get block by height in backward.
```java
long height = 15000;
List<BlockHeader> blockHeaders = wallet.listBlockHeaders(height, 10);;
```

### getTransaction

Get transaction by hash.
```java
TxHash txHash = TxHash.of("6azWEDnnQFw6shSNVxsMkXEaDH8z9WFpaMQdMqjifh6c");
Transaction transaction = wallet.getTransaction(txHash);
```

### getReceipt

Get block by height in backward.
```java
ContractTxHash contractTxHash = ContractTxHash.of("9mAevUiS69PimB3sprSuVEWqfE9P6STrFkdbAK4rSm93");
ContractTxReceipt receipt = wallet.getReceipt(contractTxHash);
```

### getContractInterface

Get block by height in backward.
```java
ContractAddress contractAddress = ContractAddress.of("AmhHV5J5sPnaVL9Nsv7pZ7a1qU5ckMzKiJ4pqBnR9nTXR3SMrXTn");
ContractInterface contractInterface = wallet.getContractInterface(contractAddress);
```

### query

Get block by height in backward.
```java
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function("get")
    .args("key")
    .build();
ContractResult result = wallet.query(query);
```

### NonceManagable

Get currently binded account.
```java
Account account = wallet.getCurrentAccount();
```

### getCurrentAccountState

Get state of currently binded account
```java
AccountState accountState = wallet.getCurrentAccountState()
```

### getRecentlyUsedNonce

Get recently used nonce of currently binded account
```java
long nonce = wallet.getRecentlyUsedNonce();
```

### incrementAndGetNonce

Increment and get nonce of currently binded account
```java
long nonce = wallet.incrementAndGetNonce();
```

# Wallet

### bindKeyStore

Bind a _java.security.KeyStore to the wallet. This has meaning only for _Secure_ type wallet.
```java
java.security.KeyStore keyStore = java.security.KeyStore.getInstance("PKCS12");
keyStore.load(null, null);
```

### saveKey

Save key to the keystore
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
String password = "new_password";
wallet.saveKey(aergoKey, password);
```

### exportKey

Export an already saved key with an authentication
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
String password = "new_password";
wallet.saveKey(aergoKey, password);

Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.exportKey(authentication)
```

### unlock

Unlock a key in a keystore.
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
String password = "new_password";
wallet.saveKey(aergoKey, password);

Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);
```

### lock

Lock a key in a keystore.
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
String password = "new_password";
wallet.saveKey(aergoKey, password);

Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.lock(authentication);
```

### storeKeyStore

Store keystore as a file. This has meaning only for _Secure_ type wallet.
```java
AergoKey aergoKey = new AergoKeyGenerator().create();
String password = "new_password";
wallet.saveKey(aergoKey, password);

String keyStorePath = "~/store";
String keyStorePassword = "keystore_password";
wallet.storeKeyStore(keyStorePath, keyStorePassword);
```

### createName

Create a name for currently binded account. Make sure currently binded account is unlocked.
```java
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

String name = "namenamename";
TxHash namingTxHash = wallet.createName(name);
```

### updateName

Change owner of already binded name. Make sure currently binded account is unlocked.
```java
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

String name = "namenamename";
TxHash createNameTxHash = wallet.createName(name);
AccountAddress newOwner = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
TxHash updateNameTxHash = wallet.updateName(name, newOwner);
```

### sign

Sign with currently binded account. Make sure currently binded account is unlocked.
```java
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
RawTransaction rawTransaction = RawTransaction.newBuilder()
    .from(wallet.getCurrentAccount())
    .to(recipient)
    .amount(Aer.of("2", Unit.AERGO))
    .nonce(wallet.incrementAndGetNonce())
    .build();
Transaction signed = wallet.sign(rawTransaction);
```

### verify

Verify with currently binded account. Make sure currently binded account is unlocked.
```java
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
RawTransaction rawTransaction = RawTransaction.newBuilder()
    .from(wallet.getCurrentAccount())
    .to(recipient)
    .amount(Aer.of("2", Unit.AERGO))
    .nonce(wallet.incrementAndGetNonce())
    .build();
Transaction signed = wallet.sign(rawTransaction);
boolean verifyResult = wallet.verify(signed);
```

### send

Send aergo using currently binded account. Make sure currently binded account is unlocked.
```java
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
wallet.send(recipient, Aer.of("2", Unit.AERGO), Fee.getDefaultFee());
```

Send aergo with payload using currently binded account. Make sure currently binded account is unlocked.
```java
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
BytesValue payload = BytesValue.of(new byte[] {1, 2, 3});
wallet.send(recipient, Aer.of("2", Unit.AERGO), Fee.getDefaultFee(), payload);
```

### commit

Commit signed transaction.
```java
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

AccountAddress recipient = AccountAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
RawTransaction rawTransaction = RawTransaction.newBuilder()
    .from(wallet.getCurrentAccount())
    .to(recipient)
    .amount(Aer.of("2", Unit.AERGO))
    .nonce(wallet.incrementAndGetNonce())
    .build();
Transaction signed = wallet.sign(rawTransaction);
wallet.commit(signed);
```

### deploy

Deploy smart contract. Make sure currently binded account is unlocked.
```java
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

String encodedContract = "encoded_contract";
ContractDefinition contractDefinition = ContractDefinition.newBuilder()
    .encodedContract(encodedContract)
    .build();
ContractTxHash deployTxHash = wallet.deploy(contractDefinition, Fee.getDefaultFee());
```

### execute

Execute smart contract. Make sure currently binded account is unlocked.
```java
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

ContractAddress contractAddress = ContractAddress.of("AmLo9CGR3xFZPVKZ5moSVRNW1kyscY9rVkCvgrpwNJjRUPUWadC5");
ContractInterface contractInterface = wallet.getContractInterface(contractAddress);
ContractInvocation execute = contractInterface.newInvocationBuilder()
    .function("set")
    .args(1, 2, 3)
    .build();
ContractTxHash executeTxHash = wallet.execute(execute, Fee.getDefaultFee());
```