# Contract invocation

## Deploy

You have the following smart contract code written in lua.

You have to convert smart contract code to a payload form with [_aergoluac_](https://github.com/aergoio/aergo/wiki/tools_aergoluac)

```sh
> aergoluac --payload contract.lua
MbxrqKZgf824iddWhVpBC7sq14YRXemQemhQkBWJKE...
```

Just read this and deploy it

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .build();

// making account
Account account = new AccountFactory().create(new AergoKeyGenerator().create());

// read encodedContract from a file
String encodedContract = ...

// constructor arguments
String deployKey = "deployKey";
int deployIntVal = 123;
String deployStringVal = "deployStringVal";

// making definition
ContractDefinition contractDefinition = ContractDefinition.newBuilder()
    .encodedContract(encodedContract)
    .constructorArgs(deployKey, deployIntVal, deployStringVal)
    .build();

// deploy transaction hash
ContractTxHash deployTxHash = aergoClient.getContractOperation().deploy(account, contractDefinition, account.incrementAndGetNonce(), Fee.getDefaultFee());

// wait for next block to generate
Thread.sleep(1500L);

// check the receipt and get contract interface from contract address
ContractAddress contractAddress = aergoClient.getContractOperation().getReceipt(deployTxHash).getContractAddress();
ContractInterface contractInterface = aergoClient.getContractOperation().getContractInterface(contractAddress);

// close client
aergoClient.close();
```

You can check the value set by constructor by making query invocation.

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .build();

// making account
Account account = new AccountFactory().create(new AergoKeyGenerator().create());

// building query invocation
String queryFunction = "get";
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function(queryFunction)
    .args(deployKey)
    .build();

// query request
ContractResult queryResult = aergoClient.getContractOperation().query(query);

// bind query data to java object
Data data = queryResult.bind(Data.class);

// close client
aergoClient.close();
```

## Execute

You can execute contract function using contract interface

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .build();

// making account
Account account = new AccountFactory().create(new AergoKeyGenerator().create());

// execution arguments
String executeFunction = "set";
String executeKey = "executeKey";
int executeIntVal = 456;
String executeStringVal = "executeStringVal";

// build invocation
ContractInvocation execute = contractInterface.newInvocationBuilder()
    .function(executeFunction)
    .args(executeKey, executeIntVal, executeStringVal)
    .build();

// execute invocation
aergoClient.getContractOperation().execute(account, execute, account.incrementAndGetNonce(), Fee.getDefaultFee());

// wait for next block to generate
Thread.sleep(1500L);

// building query invocation
String queryFunction = "get";
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function(queryFunction)
    .args(deployKey)
    .build();

// query request
ContractResult queryResult = aergoClient.getContractOperation().query(query);

// bind query data to java object
Data data = queryResult.bind(Data.class);

// close client
aergoClient.close();
```

## Query

You already have seen the way binding contract query result to java object. Since query result is in json format, you can bind it to java object with matching field name and type.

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
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .build();

// get execution result by making query invocation
String queryFunction = "get";
String someKey = "key";
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function(queryFunction)
    .args(someKey)
    .build();

// query request
ContractResult queryResult = aergoClient.getContractOperation().query(query);

// bind query data to java object
// Data class must be same as json format
Data data = queryResult.bind(Data.class);

// close client
aergoClient.close();
```