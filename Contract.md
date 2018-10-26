# Contract

Aergo chain execute smart contract with a payload in transaction. The payload is base58 with checksum encoded form (with some additional protocol) of raw lua contract code.  
eg.
```lua
function hello(say)
  print("Hello " .. say)
end

function getHello(say)
  return "Hello " .. say
end
abi.register(hello)
abi.register(getHello)
```

Heraxx series don't provide conversion to payload form. Anyone who want to deploy smart contract should use `aergoluac` compiler. With `--payload` option, we can generate payload form of contract code.
```sh
> aergoluac --payload hello.lua
MbxrqKZgf824iddWhVpBC7sq14YRXemQemhQkBWJKEdovZJ1F6AeXTVPvo8o7it5air7mkuYWVJ2G3EpmnmbtdU5nbJ49LvrTwVaNt91q1zQW2nrjYexLdwwBidQ7BGP5FCR5esRuk7AeEb72u6EQZTgeT7gEzKCbdJSNxPHstDNb2atpmT5SjuncTSohFGwnfdgwxz1ZsuW8VzJFtV5LCKkUAGPkRLZBPUeDvtQrNdzVH3jBUhSKJPMxXT575qRenSpvcLZv8PXaegRyEFWDVDe
```

It's base58 with checksum encoded form. So, use in a heraj like:
```java
Base58WithChecksum encodedPayload = () -> "${contract_payload}"
```

## Deployment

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

If we wait to next block generate and contract has no error, contract will be defined. To get a contract address, we should get a receipt of smart contract deployment.
```java
ContractTxReceipt definitionReceipt = aergoClient.getContractOperation().getReceipt(deployTxHash);
ContractAddress contractAddress = definitionReceipt.getContractAddress();
```

We can get contract interface (abi of smart contract) with contract address.
```java
ContractInterface contractInterface = aergoClient.getContractOperation().getContractInterface(contractAddress);
```

## Invocation (Execution)

Contract invocation is calling smart contract function already defined in a deployment. Contract function can be obtained by name from contract interface.
```java
ContractFunction execFunction = contractInterface.findFunction("getConsVal").get();
```

To invocate it, instantiate `ContractInvocation`.
```java
ContractInvocation execInvocation = ContractInvocation.of(contractAddress, execFunction);
```

If contract function has an arguments, we can pass it.
```java
ContractInvocation execInvocation = ContractInvocation.of(contractAddress, execFunction, "123", "Two");
```

To execute it, use aergo client.
```java
ContractTxHash executionTxHash = aergoClient.getContractOperation().execute(account, execInvocation, Fee.of(1L, 1L));
```

We can get execution status by contract transaction hash. Contract invocation is also processed after next block is generated. So after enough time, we can get receipt of contract invocation. 
```java
ContractTxReceipt executionReceipt = aergoClient.getContractOperation().getReceipt(executionTxHash);
```

## Query

Contract query is an invocation of contract function already defined in deployment. But unlike contract execution, it's not building transaction. So, just instantiate contract invocation and make query request with aergo client.
```java
ContractFunction queryFunction = contractInterface.findFunction("get").get();
ContractInvocation query = ContractInvocation.of(contractAddress, queryFunction);
ContractResult queryResult = aergoClient.getContractOperation().query(query);
```

Contract query result is a json format. eg.
```sh
System.out.println(queryResult);
-> {"val1":"Someone","val2":32}
```

We can easily bind contract result with jackson library. Note that we use lombok library to define getter, setter, toString.
```java
@ToString
public static class Data {
  @Getter
  @Setter
  protected String va1;

  @Getter
  @Setter
  protected int val2;
}

ContractResult queryResult = aergoClient.getContractOperation().query(query);
Data data = queryResult.bind(Data.class);

System.out.println(data)
-> Data(val1=Someone, val2=32)
```