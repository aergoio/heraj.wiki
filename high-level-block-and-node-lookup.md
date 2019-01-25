# Block lookup

We provide apis to lookup block state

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

BlockHash bestBlockHash = wallet.getBestBlockHash();
long bestBlockHeight = wallet.getBestBlockHeight();

// get block by hash
Block blockByhash = wallet.getBlock(bestBlockHash);

// get block by height
Block blockByHeight = wallet.getBlock(bestBlockHeight);

// close wallet
wallet.close();
```

## Lookup block headers

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

BlockHash bestBlockHash = wallet.getBestBlockHash();
long bestBlockHeight = wallet.getBestBlockHeight();

// list 10 block headers from corresponding block in backword
List<BlockHeader> blockHeadersByHash = wallet.listBlockHeaders(bestBlockHash, 10);

// list 10 block headers from corresponding block in backword
List<BlockHeader> blockHeadersByHeight = wallet.listBlockHeaders(bestBlockHeight, 10);

// close wallet
wallet.close();
```