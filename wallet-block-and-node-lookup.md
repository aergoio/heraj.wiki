# Block, Node lookup

We provide apis to lookup block and node state

## Lookup best block info

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// get best block hash
BlockHash bestBlockHash = wallet.getBestBlockHash();

// get best block by height
long bestBlockHeight = wallet.getBestBlockHeight();

// close wallet
wallet.close();
```

## Lookup block info

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

BlockHash blockHash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
long blockHeight = 100L;

// get block header by hash
BlockHeader blockHeaderByHash = wallet.getBlockHeader(blockHash);

// get block header by height
BlockHeader blockHeaderByHeight = wallet.getBlockHeader(blockHeight);

// list 10 block headers from corresponding block in backword
List<BlockHeader> blockHeadersByHash = wallet.listBlockHeaders(blockHash, 10);

// list 10 block headers from corresponding block in backword
List<BlockHeader> blockHeadersByHeight = wallet.listBlockHeaders(blockHeight, 10);

// get block by hash
Block blockByhash = wallet.getBlock(blockHash);

// get block by height
Block blockByHeight = wallet.getBlock(blockHeight);

// close wallet
wallet.close();
```

## Lookup node status

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// get chain id hash of connected node
ChainIdHash chainIdHash = wallet.getChainIdHash();

// get blockchain status of connected node
BlockchainStatus blockchainStatus = wallet.getBlockchainStatus();

// get chain info of connected node
ChainInfo chainInfo = wallet.getChainInfo();

// get metrics of connected node
NodeStatus nodeStatus = wallet.getNodeStatus();

// list peers of connected node
List<Peer> peers = wallet.listNodePeers();

// peer metrics of connected node
List<PeerMetric> peersMetrics = wallet.listPeerMetrics();

// close wallet
wallet.close();
```