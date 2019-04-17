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

// setup contract in payload form
String encodedContract = "MbxrqKZgf824iddWhVpBC7sq14YRXemQemhQkBWJKE...";

// making definition
ContractDefinition contractDefinition = ContractDefinition.newBuilder()
    .encodedContract(encodedContract)
    .constructorArgs("key", 123, "some_value") // optional
    .build();

// deploy transaction
ContractTxHash deployTxHash = wallet.deploy(contractDefinition);

// wait for next block to generate
Thread.sleep(1500L);

// get contract interface
ContractAddress contractAddress = wallet.getReceipt(deployTxHash).getContractAddress();
ContractInterface contractInterface = wallet.getContractInterface(contractAddress);

// close wallet
wallet.close();
```

### By contract address

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// get contract interface
ContractAddress contractAddress = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
ContractInterface contractInterface = wallet.getContractInterface(contractAddress);

// close wallet
wallet.close();
```

## Execute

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

// get contract interface
ContractAddress contractAddress = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
ContractInterface contractInterface = wallet.getContractInterface(contractAddress);

// build invocation
ContractInvocation execute = contractInterface.newInvocationBuilder()
    .function("set")
    .args("key", 456, "some_value")
    .build();

// execute invocation
ContractTxHash executeTxHash = wallet.execute(execute);

// wait for next block to generate
Thread.sleep(1500L);

// close wallet
wallet.close();
```

## Query

```java
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// in query you don't have to unlock account since query is not a transaction

// get contract interface
ContractAddress contractAddress = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
ContractInterface contractInterface = wallet.getContractInterface(contractAddress);

// get execution result by making query invocation
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function("get")
    .args("key")
    .build();

// query request
ContractResult queryResult = wallet.query(query);

// close wallet
wallet.close();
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
// build wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// get contract interface
ContractAddress contractAddress = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
ContractInterface contractInterface = wallet.getContractInterface(contractAddress);

// get execution result by making query invocation
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function("get")
    .args("key")
    .build();

// query request
ContractResult queryResult = wallet.query(query);

// bind query data to java object
// Data class must be same as json format
Data data = queryResult.bind(Data.class);

// close wallet
wallet.close();
```