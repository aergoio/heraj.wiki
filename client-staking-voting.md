# Staking and Voting

## Stake

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// cache chain id hash
ChainIdHash chainIdHash = aergoClient.getBlockchainOperation().getChainIdHash();
aergoClient.cacheChainIdHash(chainIdHash);

// make an account with key
String exportedKey = "47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z";
String password = "password";
AergoKey key = AergoKey.of(exportedKey, password);
Account account = new AccountFactory().create(key);

// stake 100 aergo
aergoClient.getAccountOperation().stake(account, Aer.of("100", Unit.AERGO), account.incrementAndGetNonce());

// wait for next block to generate
Thread.sleep(1500L);

// get staking info
StakeInfo stakeInfo = aergoClient.getAccountOperation().getStakingInfo(account.getAddress());

// show staked 100 aergo amount
System.out.println(stakeInfo);

// close client
aergoClient.close();
```

## UnStake

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// make an account with key
String exportedKey = "47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z";
String password = "password";
AergoKey key = AergoKey.of(exportedKey, password);
Account account = new AccountFactory().create(key);

// stake 100 aergo
aergoClient.getAccountOperation().unstake(account, Aer.of("100", Unit.AERGO), account.incrementAndGetNonce());

// wait for next block to generate
Thread.sleep(1500L);

// get staking info
StakeInfo stakeInfo = aergoClient.getAccountOperation().getStakingInfo(account.getAddress());

// show staked 100 aergo amount
System.out.println(stakeInfo);

// close client
aergoClient.close();
```

## Vote

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// cache chain id hash
ChainIdHash chainIdHash = aergoClient.getBlockchainOperation().getChainIdHash();
aergoClient.cacheChainIdHash(chainIdHash);

// make an account with key
String exportedKey = "47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z";
String password = "password";
AergoKey key = AergoKey.of(exportedKey, password);
Account account = new AccountFactory().create(key);

// stake 100 aergo
aergoClient.getAccountOperation().stake(account, Aer.of("100", Unit.AERGO), account.incrementAndGetNonce());

// wait for next block to generate
Thread.sleep(1500L);

// vote with vote id : voteBP
String voteId = "voteBP";
List<String> candidates = asList(new String[] { "16Uiu2HAmV6iVGuN31sZTz2GDicFPpBr6eaHn1mVM499BGwSBf6Nb" });
aergoClient.getBlockchainOperation().vote(account, voteId, candidates, account.incrementAndGetNonce());

// wait for next block to generate
Thread.sleep(1500L);

// get total vote info of an account
AccountTotalVote totalVote = aergoClient.getBlockchainOperation().getVotesOf(account.getAddress());

// show elected bps
List<ElectedCandidate> electedBps = aergoClient.getBlockchainOperation().listElected(voteId, 23);

// close client
aergoClient.close();
```