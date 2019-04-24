# Basic concepts

## Transaction

Keep in mind. Everything is transaction. Block consists of several transactions. Blockchain is just chain of those block.

[Aergo transaction spec](https://docs.aergo.io/en/latest/specs/transactions.html)

### Chain Id Hash

Every transaction should have chain id hash for corresponding network.

## Fee

Each transaction takes a fee to block producers.

[Aergo fee spec](https://docs.aergo.io/en/latest/specs/fees.html)

## Account

Aergo follows account system. That is, each address is an single account. It has balance and nonce.

Nonce is an unique transaction id for an account. So every transaction from same sender should have different nonce value. Nonce of transaction made by single account must gradually increase. For example, if some account commit transaction with nonce 5, it would be confirmed only if a transaction with nonce 4 has been confirmed. It would stays mempool until a transaction using nonce 4 is confirmed. 

Also, a transaction with already used nonce would be directly rejected. For example, assume that current account state is "{nonce: 5, balance: 100}". Then if some account commit transaction with nonce 4, it would be rejected directly with nonce error.

[Aergo address spec](https://docs.aergo.io/en/latest/specs/addresses.html)

## Token unit

There are 3 basic units for aergo token

* aergo : 1 * 10^18 aer
* gaer : 1 * 10^9 aer
* aer : 1 * 10^0 aer

[Aergo token unit spec](https://docs.aergo.io/en/latest/specs/units.html)

## Naming system

An aergo account can have unique name. Once created, account name can be used in transaction recipient. Naming requires some amount of aergo.

[Aergo naming system](https://docs.aergo.io/en/latest/specs/names.html)

## Voting system

Aergo provides voting system. To vote candidate, an account have to stake some amount of aergo. Once staking, an account can vote. An account can vote multiple candidates. All the candidates will get the same amount of voting (unit: aergo) by a single account, which is same as the amount of staked aergo amount.

Currently it's only used to elect block producers. We have plan to expand voting target.

[Aergo consencus spec](https://docs.aergo.io/en/latest/specs/consensus.html)

## Smart contract

Smart contract is a **program** which can be executed in aergochain. It's one of the important thing in blockchain. Smart contract result is deterministic among all the nodes.

Once deploying a smart contract, it would have an unique address id (similar with account address). You can get contract abi with it.

[Aergo smart contract](https://docs.aergo.io/en/latest/smart-contracts/index.html)

Aergo provides two smart contract language

* lua
* ascl

You can write smart contract with any editor. But we recommend [atom package to writing aergo smart contract](https://github.com/aergoio/athena-ide-atom). Once write smart contract code, you have to compile it to a payload form which is used in deploying smart contract.

Aergo smart contract consists of

* Deploy : A transaction whose payload is smart contract code. Making smart contract.
* Execute : A transaction whose payload smart contract function and arguments. Change contract state.
* Query : Not transaction. By invoking smart contract function. Don't change contract state.

Normally once smart contract is deployed, it's not changed. Just a function of smart contract is invoked. You can invoke a smart contract function with abi (application binary interface). The abi is an interface for smart contract function stored in blockchain.