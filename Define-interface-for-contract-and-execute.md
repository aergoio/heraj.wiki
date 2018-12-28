We provide a module to execute smart contract just like other java interface. It you write an interface according to your smart contract function exactly, you can execute it just like other function call via wallet. It uses dynamic proxy with user-defined interface internally.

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

Which can be executed by the following interface. The interface method name, method argument count is exactly same as lua code. Note that the interface must extends _SmartContract_. For more information about writing smart contract, [see](https://github.com/aergoio/heraj/wiki/smart-contract-with-interface)

```java
public interface SmartContractInterface extends SmartContract {
  
  // mapped to contract set function (execute)
  void set(final String key, final int intVal, final String stringVal);

  // mapped to contract set function (query)
  Data get(final String key);

}
```

Writing interface must follow the following rule
1. Any method with with return type _void_ is considered as smart contract execution (make a transaction).
2. Any method with return type is considered as smart contract query (not a transaction).
3. Interface method and argument count must be same as smart contract function.
4. Interface must extend an interface `hera.contract.SmartContract`.
5. Never use the method of `hera.contract.SmartContract` in your interface. (Overloading is possible. Just NOT override it. That will be not work since those methods are considered as special method).


# Build and execute

You need wallet to use smart contract interface
```java
Wallet wallet = new WalletBuilder()
    .withEndpoint(hostname)
    .withNonBlockingConnect()
    .build(WalletType.Naive);

// create an account
AergoKey key = new AergoKeyGenerator().create();
String password = "password";
wallet.saveKey(key, password);
```

Since smart contract interface invocation is invocation via wallet interface internally, you should unlock wallet before use it.
```java
wallet.unlock(Authentication.of(key.getAddress(), password));
```

You have to bind wallet to the smart contract interface to innovate it. 
```java
// make dynamic proxy with interface
SmartContractInterface contract =
    new SmartContractFactory().create(SmartContractInterface.class, contractAddress);

// you need to bind wallet. assume wallet is unlocked
contract.bind(wallet);

// run by interface : execute
contract.bind(Fee.of(Aer.of("200", Unit.GAER));
contract.set("execKey1", 70, "execute");

// run by interface : execute
contract.bind(Fee.of(Aer.of("100", Unit.GAER));
contract.set("execKey2", 70, "execute");

// run by interface : query
Data executeResult = contract.get("execKey1");
System.out.println("Execute result: " + executeResult);
```