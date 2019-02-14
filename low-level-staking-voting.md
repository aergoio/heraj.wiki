# Staking and Voting

Staking is an action of holding aergo. Why staking? In DPOS, block producers are elected by voters. Then how to collect votes? Sending aergo to a special account? Making that account rich? No, we can collect votes with the amount of staked aergo.

## Staking

Stake

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// create an account
Account account = ...

// stake 100 aergo
aergoClient.getAccountOperation().stake(account, Aer.of("100", Unit.AERGO), account.incrementAndGetNonce());

// wait for next block to generate
Thread.sleep(1500L);

// get staking info
StakingInfo stakingInfo = aergoClient.getAccountOperation().getStakingInfo(account.getAddress());

// show staked 100 aergo amount
System.out.println(stakingInfo);

// close client
client.close();
```

UnStake

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// create an account
Account account = ...

// unstake 100 aergo
aergoClient.getAccountOperation().unstake(account, Aer.of("100", Unit.AERGO), account.incrementAndGetNonce());

// wait for next block to generate
Thread.sleep(1500L);

// get staking info
StakingInfo stakingInfo = aergoClient.getAccountOperation().getStakingInfo(account.getAddress());

// show staked 0 aergo amount
System.out.println(stakingInfo);

// close client
client.close();
```

## Voting

Vote

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// create an account
Account account = ...

// stake 100 aergo. must stake before making vote
aergoClient.getAccountOperation().stake(account, Aer.of("100", Unit.AERGO), account.incrementAndGetNonce());

// wait for next block to generate
Thread.sleep(1500L);

// vote
PeerId peerId = PeerId.of("16Uiu2HAmV6iVGuN31sZTz2GDicFPpBr6eaHn1mVM499BGwSBf6Nb");
aergoClient.getBlockchainOperation().vote(account, peerId, account.incrementAndGetNonce());

// wait for next block to generate
Thread.sleep(1500L);

// lookup votes info
List<VotingInfo> voteInfos = aergoClient.listVotesOf(account.getAddress());

// show 100 aergo for peer '16Uiu2HAmV6iVGuN31sZTz2GDicFPpBr6eaHn1mVM499BGwSBf6Nb'
System.out.println(voteInfos);

// close client
client.close();
```

Show elected block producers

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// lookup 23 elected block producers from the top voted
List<BlockProducer> elected = aergoClient.getBlockchainOperation().listElectedBlockProducers(23);

// close client
client.close();
```