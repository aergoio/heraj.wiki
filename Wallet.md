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
ContractInvocation query = contractInterface.newBuilder()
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

```java
```

### saveKey

```java
```

### exportKey

```java
```

### unlock

```java
```

### lock

```java
```

### storeKeyStore

```java
```

### createName

```java
```

### updateName

```java
```

### updateName

```java
```


### updateName

```java
```

### updateName

```java
```

### updateName

```java
```


