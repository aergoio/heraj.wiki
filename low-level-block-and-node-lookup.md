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

## Lookup block

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// get block by hash
BlockHash blockHash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
Block blockByhash = aergoClient.getBlockOperation().getBlock(blockHash);

// get block by height
long blockHeight = 100L;
Block blockByHeight = aergoClient.getBlockOperation().getBlock(blockHeight);

// close client
client.close();
```

## Lookup block headers

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// list 10 block headers from corresponding block in backword
BlockHash blockHash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");
List<BlockHeader> blockHeadersByHash = aergoClient.getBlockOperation().listBlockHeaders(blockHash, 10);

// list 10 block headers from corresponding block in backword
long blockHeight = 100L;
List<BlockHeader> blockHeadersByHeight = aergoClient.getBlockOperation().listBlockHeaders(blockHeight, 10);

// close client
client.close();
```

## Lookup node status

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// get metrics of connected node
NodeStatus nodeStatus = aergoClient.getBlockchainOperation().getNodeStatus();

// list peers of connected node
List<Peer> peers = aergoClient.getBlockchainOperation().listNodePeers();

// peer metrics of connected node
List<PeerMetric> peersMetrics = aergoClient.getBlockchainOperation().listPeerMetrics();

// close client
client.close();
```