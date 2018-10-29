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
public static class Data {
  @Getter
  @Setter
  protected String va1;

  @Getter
  @Setter
  protected int val2;
}

ContractResult queryResult = aergoClient.getContractOperation().query(query);
Data data = queryResult.bind(Data.class);

System.out.println(data)
-> Data(val1=Someone, val2=32)
```