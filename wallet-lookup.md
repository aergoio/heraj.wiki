# Lookup

We provide apis to lookup several status.

## Naming rule

* Return single object: **get**XXX
* Return multiple objects: **list**XXX

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);



/* lookup account state */

AccountAddress accountAddress = AccountAddress.of("AmPw8QLaGkd96GAYfuh9ASQB2FaK8BBUbfxArU4PrG43UMbPiKPm");

// get account state
AccountState accountState = wallet.getAccountState(accountAddress);

// get stake info
StakeInfo stakeInfo = wallet.getStakingInfo(accountAddress);

// get vote info
AccountTotalVote totalVote = wallet.getVotesOf(accountAddress);



/* lookup vote status */

// list top 23 elected block producers
List<ElectedCandidate> electedBps = wallet.listElectedBps(23);

// list top 23 elected candidates
List<ElectedCandidate> electeds = wallet.listElected("some_vote_id", 23);



/* block chain info lookup */

// get chain id hash of connected node
ChainIdHash chainIdHash = wallet.getChainIdHash();

// get blockchain status of connected node
BlockchainStatus blockchainStatus = wallet.getBlockchainStatus();

// get chain info of connected node
ChainInfo chainInfo = wallet.getChainInfo();

// list peers of connected node
List<Peer> peers = wallet.listNodePeers();

// peer metrics of connected node
List<PeerMetric> peersMetrics = wallet.listPeerMetrics();

// server info of connected node
List<String> categories = emptyList();
ServerInfo serverInfo = wallet.getServerInfo(categories);

// get metrics of connected node
NodeStatus nodeStatus = wallet.getNodeStatus();



/* block lookup */

// get best block hash
BlockHash bestBlockHash = wallet.getBestBlockHash();

// get best block by height
long bestBlockHeight = wallet.getBestBlockHeight();

BlockHash blockHash = BlockHash.of("EBYw1GBqYzmgh9c8Mx3j8eoCRb4yGum5oadGpzMPQExM");

// get block header by hash
BlockHeader blockHeaderByHash = wallet.getBlockHeader(blockHash);

// get block header by height
BlockHeader blockHeaderByHeight = wallet.getBlockHeader(100L);

// list 10 block headers from corresponding block in backward
List<BlockHeader> blockHeadersByHash = wallet.listBlockHeaders(blockHash, 10);

// list 10 block headers from corresponding block in backward
List<BlockHeader> blockHeadersByHeight = wallet.listBlockHeaders(10L, 10);

// get block by hash
Block blockByhash = wallet.getBlock(blockHash);

// get block by height
Block blockByHeight = wallet.getBlock(100L);



/* transaction lookup */

TxHash txHash = TxHash.of("EjzsrybHVDwya21wiNCVfUs8qitr3r3Qs124JzgaesWd");

// get transaction info
Transaction transaction = wallet.getTransaction(txHash);



// close wallet
wallet.close();
```