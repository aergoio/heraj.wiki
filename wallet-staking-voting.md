# Staking and Voting

Staking is an action of holding aergo. Why staking? In dPos, block producers are elected by voters. Then how to collect votes? Sending aergo to a special account? Making that account rich? No, we can collect votes with the amount of staked aergo.

## Staking

Stake

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// bind key
AergoKey aergoKey = new AergoKeyGenerator().create();
String password = "password";
wallet.saveKey(aergoKey, password);

// unlock account
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

// stake 10000 aergo
wallet.stake(Aer.of("10000", Unit.AERGO));

// wait for next block to generate
Thread.sleep(1500L);

// get staking info
StakeInfo stakingInfo = wallet.getStakingInfo();

// show staked 10000 aergo amount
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

// unstake 10000 aergo
wallet.unstake(Aer.of("10000", Unit.AERGO));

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

// bind key
AergoKey aergoKey = new AergoKeyGenerator().create();
String password = "password";
wallet.saveKey(aergoKey, password);

// unlock account
Authentication authentication = Authentication.of(aergoKey.getAddress(), password);
wallet.unlock(authentication);

// stake 10000 aergo
wallet.stake(Aer.of("10000", Unit.AERGO));

// stake 10000 aergo. must stake before making vote
wallet.stake(Aer.of("10000", Unit.AERGO));

// wait for next block to generate
Thread.sleep(1500L);

// vote
List<String> candidates = new ArrayList<String>();
candidates.add("16Uiu2HAmV6iVGuN31sZTz2GDicFPpBr6eaHn1mVM499BGwSBf6Nb");
wallet.voteBp(candidates);

//wait for next block to generate
Thread.sleep(1500L);

// lookup vote total of currently binded account
AccountTotalVote voteTotal = wallet.getVotes();

// show 10000 aergo for '16Uiu2HAmV6iVGuN31sZTz2GDicFPpBr6eaHn1mVM499BGwSBf6Nb'
System.out.println(voteTotal);

// close wallet
wallet.close();
```

Show elected block producers

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// lookup top 23 elected block block producers
List<ElectedCandidate> elected = wallet.listElectedBps(23);

// close wallet
wallet.close();```java
```