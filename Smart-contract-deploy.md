# Deploy

Aergo chain execute smart contract with a payload in transaction. The payload is base58 with checksum encoded form (with some additional protocol) of raw lua contract code.  
eg.
```lua
function constructor(key, arg1, arg2)
  system.setItem(key, {intVal=arg1, stringVal=arg2})
end

function set(key, arg1, arg2)
  system.setItem(key, {intVal=arg1, stringVal=arg2})
end

function get(key)
  return system.getItem(key)
end

abi.register(set, get)
```

## Make payload form

Heraxx series don't provide conversion to payload form. Anyone who want to deploy smart contract should use `aergoluac` compiler. With `--payload` option, we can generate payload form of contract code.
```sh
> aergoluac --payload hello.lua
MbxrqKZgf824iddWhVpBC7sq14YRXemQemhQkBWJKEdovZJ1F6AeXTVPvo8o7it5air7mkuYWVJ2G3EpmnmbtdU5nbJ49LvrTwVaNt91q1zQW2nrjYexLdwwBidQ7BGP5FCR5esRuk7AeEb72u6EQZTgeT7gEzKCbdJSNxPHstDNb2atpmT5SjuncTSohFGwnfdgwxz1ZsuW8VzJFtV5LCKkUAGPkRLZBPUeDvtQrNdzVH3jBUhSKJPMxXT575qRenSpvcLZv8PXaegRyEFWDVDe
```

## Deploy smart contract

To deploy contract, we should make `ContractDefinition` instance.
```java
Base58WithChecksum encodedPayload = () -> "${contract_payload}"
ContractDefinition definition = ContractDefinition.of(encodedPayload);
```

If contract has constructor, we can pass constructor arguments. Make sure that type of constructor argument can be processed correctly in contract code.
```java
Base58WithChecksum encodedPayload = () -> "${contract_payload}"
ContractDefinition definition = ContractDefinition.of(encodedPayload, 32, "One");
```

After instantiate `ContractDefinition`, we can deploy it with aergo client.
```java
ContractTxHash deployTxHash = aergoClient.getContractOperation().deploy(account, definition, Fee.of(1L, 1L));
```

If we wait to next block to generate and contract has no error, contract will be defined. To get a contract address, we should get a receipt of smart contract deployment.
```java
ContractTxReceipt definitionReceipt = aergoClient.getContractOperation().getReceipt(deployTxHash);
ContractAddress contractAddress = definitionReceipt.getContractAddress();
```

We can get contract interface (abi of smart contract) with contract address.
```java
ContractInterface contractInterface = aergoClient.getContractOperation().getContractInterface(contractAddress);
```