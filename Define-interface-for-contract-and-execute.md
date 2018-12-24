# Writing an interface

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

Which can be executed by the following interface. Note that the interface must extends _SmartContract_.
```java

public interface SmartContractInterface extends SmartContract {
  
  // mapped to contract set function (execute)
  void set(final String key, final int intVal, final String stringVal);

  // mapped to contract set function (query)
  Data get(final String key);

}
```

# Using it

Once you write an interface, you can use it with wallet.
```java
final Wallet wallet = new WalletBuilder()
    .withEndpoint(hostname)
    .withNonBlockingConnect()
    .build(WalletType.Naive);

// create an account
final AergoKey key = new AergoKeyGenerator().create();
final String password = "password";

// save and unlock it
wallet.saveKey(key, password);
wallet.unlock(Authentication.of(key.getAddress(), password));

// deploy logic
...

// get contract interface
final ContractAddress contractAddress = definitionReceipt.getContractAddress();

// make dynamic proxy with interface
final SmartContractInterface contract =
    new SmartContractFactory().create(SmartContractInterface.class, contractAddress);
contract.bind(wallet);

// run by interface : execute
contract.bind(Fee.getDefaultFee());
contract.set("execKey", 70, "execute");

sleep(1500L);

// run by interface : query
final Data executeResult = contract.get("executeKey");
System.out.println("Execute result: " + executeResult);
```

For more details about writing interface, [see](https://github.com/aergoio/heraj/wiki/smart-contract-with-interface)