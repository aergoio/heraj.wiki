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

## Lookup block

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// get block by hash
BlockHash blockHash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Block blockByhash = wallet.getBlock(blockHash);

// get block by height
long blockHeight = 100L;
Block blockByHeight = wallet.getBlock(blockHeight);

// close wallet
wallet.close();
```

## Lookup block headers

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// list 10 block headers from corresponding block in backword
BlockHash blockHash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
List<BlockHeader> blockHeadersByHash = wallet.listBlockHeaders(blockHash, 10);

// list 10 block headers from corresponding block in backword
long blockHeight = 100L;
List<BlockHeader> blockHeadersByHeight = wallet.listBlockHeaders(blockHeight, 10);

// close wallet
wallet.close();
```

## Lookup node status

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// get metrics of connected node
NodeStatus nodeStatus = wallet.getNodeStatus();

// list peers of connected node
List<Peer> peers = wallet.listNodePeers();

// peer metrics of connected node
List<PeerMetric> peersMetrics = wallet.listPeerMetrics();

// close wallet
wallet.close();
```