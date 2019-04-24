# Contract invocation

Assume you have following lua smart contract

```lua
function constructor(key, arg1, arg2)
  if key ~= nil then
    system.setItem(key, {intVal=arg1, stringVal=arg2})
  end
end

function set(key, arg1, arg2)
  system.setItem(key, {intVal=arg1, stringVal=arg2})
end

function get(key)
  return system.getItem(key)
end

abi.register(set)
abi.register_view(get)
```

## Contract interface

### By deploying

```java
// build aergoClient
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// cache chain id hash
ChainIdHash chainIdHash = aergoClient.getBlockchainOperation().getChainIdHash();
aergoClient.cacheChainIdHash(chainIdHash);

// create an account
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);

// setup contract in payload form
String encodedContract = "MbxrqKZgf824iddWhVpBC7sq14YRXemQemhQkBWJKE...";

// making definition
ContractDefinition contractDefinition = ContractDefinition.newBuilder()
    .encodedContract(encodedContract)
    .constructorArgs("key", 123, "some_value") // optional
    .build();

// deploy transaction
ContractTxHash deployTxHash = aergoClient.getContractOperation().deploy(account, contractDefinition, account.incrementAndGetNonce());

// wait for next block to generate
Thread.sleep(1500L);

// get contract interface
ContractAddress contractAddress = aergoClient.getContractOperation().getReceipt(deployTxHash).getContractAddress();
ContractInterface contractInterface = aergoClient.getContractOperation().getContractInterface(contractAddress);

// close client
aergoClient.close();
```

### By contract address

```java
// build aergoClient
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// cache chain id hash
ChainIdHash chainIdHash = aergoClient.getBlockchainOperation().getChainIdHash();
aergoClient.cacheChainIdHash(chainIdHash);

// get contract interface
ContractAddress contractAddress = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
ContractInterface contractInterface = aergoClient.getContractOperation().getContractInterface(contractAddress);

// close client
aergoClient.close();
```

## Execute

```java
// build aergoClient
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// cache chain id hash
ChainIdHash chainIdHash = aergoClient.getBlockchainOperation().getChainIdHash();
aergoClient.cacheChainIdHash(chainIdHash);

// create an account
AergoKey aergoKey = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(aergoKey);

// get contract interface
ContractAddress contractAddress = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
ContractInterface contractInterface = aergoClient.getContractOperation().getContractInterface(contractAddress);

// build invocation
ContractInvocation execute = contractInterface.newInvocationBuilder()
    .function("set")
    .args("key", 456, "some_value")
    .build();

// execute invocation
ContractTxHash executeTxHash = aergoClient.getContractOperation().execute(account, execute, account.incrementAndGetNonce());

// wait for next block to generate
Thread.sleep(1500L);

// close aergoClient
aergoClient.close();
```

## Query

```java
// build aergoClient
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// cache chain id hash
ChainIdHash chainIdHash = aergoClient.getBlockchainOperation().getChainIdHash();
aergoClient.cacheChainIdHash(chainIdHash);

// get contract interface
ContractAddress contractAddress = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
ContractInterface contractInterface = aergoClient.getContractOperation().getContractInterface(contractAddress);

// get execution result by making query invocation
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function("get")
    .args("key")
    .build();

// query request
ContractResult queryResult = aergoClient.getContractOperation().query(query);

// close client
aergoClient.close();
```

### Binding

Json formatted query return value can be easily binded to java object.

```java
public class Data {

  protected int intVal;

  protected String stringVal;

  public int getIntVal() {
    return intVal;
  }

  public void setIntVal(int intVal) {
    this.intVal = intVal;
  }

  public String getStringVal() {
    return stringVal;
  }

  public void setStringVal(String stringVal) {
    this.stringVal = stringVal;
  }

}
```

```java
// build aergoClient
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// get contract interface
ContractAddress contractAddress = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
ContractInterface contractInterface = aergoClient.getContractInterface(contractAddress);

// get execution result by making query invocation
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function("get")
    .args("key")
    .build();

// query request
ContractResult queryResult = aergoClient.getContractOperation().query(query);

// bind query data to java object
// Data class must be same as json format
Data data = queryResult.bind(Data.class);

// close client
aergoClient.close();
```