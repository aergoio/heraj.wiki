# Execute

Contract invocation is calling smart contract function already defined in a deployment. Contract function can be obtained by name from contract interface.
```java
ContractFunction execFunction = contractInterface.findFunction("set").get();
```

To invocate it, instantiate `ContractInvocation`.
```java
ContractInvocation execInvocation = ContractInvocation.of(contractAddress, execFunction);
```

If contract function has an arguments, we can pass it.
```java
ContractInvocation execInvocation = ContractInvocation.of(contractAddress, execFunction, "key", "Someone", 32);
```

To execute it, use aergo client.
```java
ContractTxHash executionTxHash = aergoClient.getContractOperation().execute(account, execInvocation, Fee.of(1L, 1L));
```

We can get execution status by contract transaction hash. Contract invocation is also processed after next block is generated. So after enough time, we can get receipt of contract invocation.
```java
ContractTxReceipt executionReceipt = aergoClient.getContractOperation().getReceipt(executionTxHash);
```