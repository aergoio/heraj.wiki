# Interface for contract

We provide a module to execute smart contract just like other java interface. If you write an interface corresponding to your smart contract function exactly, you can execute it just like other function call via wallet. It uses dynamic proxy with user-defined interface internally.

## Defining interface

### Lua

Lua has 8 types _nil, boolean, number, string, function, userdata, thread, and table_ according to [lua 5.1 official documentation](https://www.lua.org/manual/5.1/manual.html#2.2).

We support only 4 basic types which can be mapped to java type.
- nil     : null
- boolean : boolean
- number  : int, long, float, double
- string  : String

Writing interface must follow the following rule
1. Any method **without return (return void)** is considered as **smart contract execution** (make a transaction).
2. Any method **with return type** is considered as **smart contract query** (doesn't make a transaction).
3. Interface **method and argument count** must be **same as lua code**.
4. Interface **must extend an interface `hera.contract.SmartContract`**.
5. Never use **the method of `hera.contract.SmartContract`** in your interface. (Overloading is possible. Just **NOT override it**. That will not work since those methods are considered as special method).

Assume you have the following smart contract code written in lua.

```lua
function setNil(nilArg)
  system.setItem("nil", nilArg)
end

function getNil()
  return system.getItem("nil")
end

function setBoolean(booleanArg)
  system.setItem("boolean", booleanArg)
end

function getBoolean()
  return system.getItem("boolean")
end

function setNumber(numberArg)
  system.setItem("number", numberArg)
end

function getNumber()
  return system.getItem("number")
end

function setString(stringArg)
  system.setItem("string", stringArg)
end

function getString()
  return system.getItem("string")
end

abi.register(
  setNil, getNil,
  setBoolean, getBoolean,
  setNumber, getNumber,
  setString, getString
)
```

Then interface would be

```java
public interface ValidInterface extends SmartContract {

  void setNil(Object nilArg);

  Object getNil();

  void setBoolean(boolean booleanArg);

  boolean getBoolean();

  void setNumber(int numberArg);

  int getNumber();

  void setString(String stringArg);

  String getString();

}
```

## Using interface

Run is simple. Just bind any _Wallet_ with unlocked key.
```java
// create a wallet
Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);

// unlock key    
String password = "password";
AergoKey key = new AergoKeyGenerator().create();
wallet.saveKey(key, password);
wallet.unlock(Authentication.of(key.getAddress(), password));

// we already have deployed smart contract
ContractAddress contractAddress = "...";

// create interface
ValidInterface smartContarct =
    new SmartContractFactory().create(ValidInterface.class, contractAddress);

// bind wallet to interface
smartContarct.bind(wallet);

// set the fee of smart contract execution this can be changed later
smartContarct.bind(Fee.getDefaultFee());

// contract execution
// you have to wait the execution to be executed
// since contract execution is executed when next block is generated
// this would not take long (1~2 seconds)
smartContarct.setNil(null);
smartContarct.setBoolean(true);
smartContarct.setNumber(20000);
smartContarct.setString("stringVal");

// contract query
Object nilVal = smartContarct.getNil();
boolean boolVal = smartContarct.getBoolean();
int numVal = smartContarct.getNumber();
String strVal = smartContarct.getString();

// close walle
wallet.close();
```