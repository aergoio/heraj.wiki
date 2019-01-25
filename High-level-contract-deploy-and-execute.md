Smart contract is an program which can be executed in aergochain. It's one of the important thing in blockchain. Once you write a smart contract and deploy it, smart contract execution result is deterministic - wherever you request an execution, the results are the same. In aergo, smart contract has 3 major part
- Deploy
- Execute
- Query

Deployment and execution are making transaction whereas the query isn't. Writing smart contract is just to write executable code. For more information about writing smart contract, see [aergo smart contract](https://github.com/aergoio/aergo/wiki/smart-contract). Once you write it, you can deploy it. After deploy it you can execute or query by making innovation of execution or query. Execution and query are just done by calling function in smart contract code.   

# Deploy

You have the following smart contract code written in lua.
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

abi.register(set, get)
```

Which is modeling of the following object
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

You have to make smart contract code as a payload form with [_aergoluac_](https://github.com/aergoio/aergo/wiki/tools_aergoluac)
```sh
> aergoluac --payload contract.lua
MbxrqKZgf824iddWhVpBC7sq14YRXemQemhQkBWJKE...
```

Just read this and deploy it
```java
String encodedContract = ... // something read logic eg. File, InputStream, ...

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
ContractTxHash deployTxHash = wallet.deploy(contractDefinition, Fee.getDefaultFee());

// wait for next block to generate
Thread.sleep(1500L);

// check the receipt and get contract interface from contract address
ContractAddress contractAddress = wallet.getReceipt(deployTxHash).getContractAddress();
ContractInterface contractInterface = wallet.getContractInterface(contractAddress);
```

You can check the value set by constructor by making query invocation. 
```java
String queryFunction = "get";
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function(queryFunction)
    .args(deployKey)
    .build();

Data data = wallet.query(query).bind(Data.class);
System.out.println(data);
```

# Execute

You can execute contract function using contract interface
```java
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

wallet.execute(execute, Fee.getDefaultFee());

// wait for next block to generate
Thread.sleep(1500L);

// get execution result by making query invocation
String queryFunction = "get";
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function(queryFunction)
    .args(executeKey)
    .build();

Data data = wallet.query(query).bind(Data.class);
System.out.println(data);
```

# Query

You already saw the way binding contract query result to java object. Since query result is in json format, you can bind it to java object with matching field name and type.

You can make query invocation using contractInterface
```java
// get execution result by making query invocation
String queryFunction = "get";
String someKey = "key";
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function(queryFunction)
    .args(someKey)
    .build();

// Data class must be same as json format 
Data data = wallet.query(query).bind(Data.class);
System.out.println(data);
```