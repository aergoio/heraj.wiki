# Staking and Voting

Staking is an action of holding aergo. Why staking? In DPOS, block producers are elected by voters. Then how to collect votes? Sending aergo to a special account? Making that account rich? No, we can collect votes with the amount of staked aergo.

## Staking

Stake

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// bind key and unlock
...

// stake 100 aergo
wallet.stake(Aer.of("100", Unit.AERGO));

// wait for next block to generate
Thread.sleep(1500L);

// get staking info
StakingInfo stakingInfo = wallet.getStakingInfo();

// show staked 100 aergo amount
System.out.println(stakingInfo);

// close wallet
wallet.close();
```

UnStake

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// bind key and unlock
...

// unstake 100 aergo
wallet.unstake(Aer.of("100", Unit.AERGO));

// wait for next block to generate
Thread.sleep(1500L);

// get staking info
StakingInfo stakingInfo = wallet.getStakingInfo();

// show staked 0 aergo amount
System.out.println(stakingInfo);

// close wallet
wallet.close();
```

## Voting

Vote

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// bind key and unlock
...

// stake 100 aergo. must stake before making vote
wallet.stake(Aer.of("100", Unit.AERGO));

// wait for next block to generate
Thread.sleep(1500L);

// vote
PeerId peerId = PeerId.of("16Uiu2HAmV6iVGuN31sZTz2GDicFPpBr6eaHn1mVM499BGwSBf6Nb");
wallet.vote(peerId);

// wait for next block to generate
Thread.sleep(1500L);

// lookup votes info
List<VotingInfo> voteInfos = wallet.listVotes();

// show 100 aergo for peer '16Uiu2HAmV6iVGuN31sZTz2GDicFPpBr6eaHn1mVM499BGwSBf6Nb'
System.out.println(voteInfos);

// close wallet
wallet.close();
```

Show elected block producers

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// lookup elected block producers
List<BlockProducer> elected = wallet.listElectedBlockProducers();

// close wallet
wallet.close();
```