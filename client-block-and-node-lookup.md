# Block, Node lookup

We provide apis to lookup block and node state

## Lookup best block info

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// get best block hash
BlockHash bestBlockHash = aergoClient.getBlockchainOperation().getBlockchainStatus().getBestBlockHash();

// get best block by height
long bestBlockHeight = aergoClient.getBlockchainOperation().getBlockchainStatus().getBestBlockHeight();

// close client
client.close();
```

## Lookup block info

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

BlockHash blockHash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
long blockHeight = 100L;

// get block header by hash
BlockHeader blockHeaderByhash = aergoClient.getBlockOperation().getBlockHeader(blockHash);

// get block header by height
BlockHeader blockHeaderByHeight = aergoClient.getBlockOperation().getBlockHeader(blockHeight);

// list 10 block headers from corresponding block in backword
List<BlockHeader> blockHeadersByHash = aergoClient.getBlockOperation().listBlockHeaders(blockHash, 10);

// list 10 block headers from corresponding block in backword
List<BlockHeader> blockHeadersByHeight = aergoClient.getBlockOperation().listBlockHeaders(blockHeight, 10);

// get block by hash
Block blockByhash = aergoClient.getBlockOperation().getBlock(blockHash);

// get block by height
Block blockByHeight = aergoClient.getBlockOperation().getBlock(blockHeight);

// close client
client.close();
```

## Lookup node status

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// get chain info of connected node
ChainInfo chainInfo = aergoClient.getBlockchainOperation().getChainInfo();

// get metrics of connected node
NodeStatus nodeStatus = aergoClient.getBlockchainOperation().getNodeStatus();

// list peers of connected node
List<Peer> peers = aergoClient.getBlockchainOperation().listNodePeers();

// peer metrics of connected node
List<PeerMetric> peersMetrics = aergoClient.getBlockchainOperation().listPeerMetrics();

// close client
client.close();
```