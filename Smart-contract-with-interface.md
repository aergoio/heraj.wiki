# Lua

lua has 8 types _nil, boolean, number, string, function, userdata, thread, and table_ according to [lua 5.1 official documentation](https://www.lua.org/manual/5.1/manual.html#2.2).

We support only 4 basic types which can be mapped to java type.
- nil     : null
- boolean : boolean
- number  : int, long, float, double
- string  : String

Writing interface is simple. Just use the supported with the following rule
1. Any method with with return type _void_ is considered as smart contract execution (make a transaction).
2. Any method with return type is considered as smart contract query (not a transaction).
3. Interface method and argument count must be same as smart contract function.
4. Interface must extend an interface `hera.contract.SmartContract`.
5. Never use the method of `hera.contract.SmartContract` in your interface. (Overloading is possible. Just NOT override it. That will be not work since those methods are considered as special method).

Now let's make a interface. You have the following smart contract code written in lua.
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

Interface may be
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

It looks strange since lua setItem code are the same. This is because lua is dynamically typed language whereas java is statically typed language. But if you write lua code quite well, use with an any type may lead to strange behavior. Java, a statically typed language, is helpful to prevent such a mistake.  
Consider interface as an intention holder of smart contract writer (Writer : I want this function to used with string argument!) and a simple wrapper to the smart contract.

Run is simple. Just bind any _Wallet_ with unlocked key.
```java
final Wallet wallet = new WalletBuilder()
    .withEndpoint("localhost:7845")
    .build(WalletType.Naive);
final String password = "password";
final AergoKey key = new AergoKeyGenerator().create();
wallet.saveKey(key, password);
wallet.unlock(Authentication.of(key.getAddress(), password));

final ValidInterface smartContarct =
    new SmartContractFactory().create(ValidInterface.class, contractAddress);
smartContarct.bind(wallet);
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
smartContarct.getNil();
smartContarct.getBoolean();
smartContarct.getNumber();
smartContarct.getString();