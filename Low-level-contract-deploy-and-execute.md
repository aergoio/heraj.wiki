To get an information of writing smart contract, see [aergo smart contract](https://github.com/aergoio/aergo/wiki/smart-contract)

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
AergoClient aergoClient = new AergoClientBuilder()
    .withNonBlockingConnect()
    .withEndpoint("localhost:7845")
    .withTimeout(1000L, TimeUnit.MILLISECONDS)
    .withRetry(3, 5, TimeUnit.SECONDS)
    .build();

Account account = new AccountFactory().create(new AergoKeyGenerator().create());

String encodedContract = ... // something read logic eg. File, InputStream, ...
String deployKey = "deployKey";
int deployIntVal = 123;
String deployStringVal = "deployStringVal";
ContractDefinition contractDefinition = ContractDefinition.newBuilder()
    .encodedContract(encodedContract)
    .constructorArgs(deployKey, deployIntVal, deployStringVal)
    .build();

ContractTxHash deployTxHash = aergoClient.deploy(account, contractDefinition, 
     account.incrementAndGetNonce(), Fee.getDefaultFee());

// wait for next block to generate
Thread.sleep(1500L);

// check the receipt and get contract interface from contract address
ContractAddress contractAddress = aergoClient.getReceipt(deployTxHash).getContractAddress();
ContractInterface contractInterface = aergoClient.getContractInterface(contractAddress);
```

You can check the value set by constructor
```java
String queryFunction = "get";
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function(queryFunction)
    .args(deployKey)
    .build();

Data data = aergoClient.query(query).bind(Data.class);
```

# Execute

You can execute contract function using contract interface
```java
String executeFunction = "set";
String executeKey = "executeKey";
int executeIntVal = 456;
String executeStringVal = "executeStringVal";
ContractInvocation execute = contractInterface.newInvocationBuilder()
    .function(executeFunction)
    .args(executeKey, executeIntVal, executeStringVal)
    .build();

aergoClient.execute(account, execute, account.incrementAndGetNonce(), Fee.getDefaultFee());

// wait for next block to generate
Thread.sleep(1500L);

String queryFunction = "get";
ContractInvocation query = contractInterface.newInvocationBuilder()
    .function(queryFunction)
    .args(deployKey)
    .build();

Data data = aergoClient.query(query).bind(Data.class);
```
