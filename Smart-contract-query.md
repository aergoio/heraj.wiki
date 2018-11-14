# Query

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

## Bind

We can easily bind contract result with jackson library. Note that we use lombok library to define getter, setter, toString.
```java
@ToString
public class Data {

  protected int val1;

  protected String val2;

  public int getVal1() {
    return val1;
  }

  public void setVal1(int val1) {
    this.val1 = val1;
  }

  public String getVal2() {
    return val2;
  }

  public void setVal2(String val2) {
    this.val2 = val2;
  }

  @Override
  public String toString() {
    return String.format("val1: %d, val2: %s", val1, val2);
  }
}

ContractResult queryResult = aergoClient.getContractOperation().query(query);
Data data = queryResult.bind(Data.class);

System.out.println(data)
-> Data(val1=Someone, val2=32)
```