# ResultOrErrorFuture

ResultOrErrorFuture is a future of ResultOrError. It extends EitherFuture which extends java Future. EitherFuture is same as java Future except for it doesn't throw exception when cancel or get method is called. ResultOrErrorFuture is similar with java 8 CompletableFuture (both have complete method and can be used to build async function chain). As the ResultOrError holds error when occurs, ResultOrErrorFuture also holds an error when occurs. Async function chain is an callback chain when target of future is complete. ResultOrErrorFuture can be used to build a async function chain and a function chain is executed only if no error occurred during a function chain.  
eg.
```java
import static hera.api.tupleorerror.FunctionChain.fail;
import static hera.api.tupleorerror.FunctionChain.success;

public static void main(String[] args) {
  ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> success(3));
  ResultOrErrorFuture<Boolean> chain = future.map(Object::toString).map(String::length)
      .filter(l -> l < 2).ifPresent(System.out::println);
  ResultOrError result = chain.get(); // returns immediately
}
```
If you are familiar with java 8 Optional, it is easy to understand the operations. Java 8 Optional has a map method and it's executed only if a real value of Optional isn't null. ResultOrError operates very similiary. The above example takes 4 step:
1. Apply Object::toString only if ResultOrError has a result
2. Apply String::length only if ResultOrError has a result
3. Filter a value whose length < 2 if only if ResultOrError has a result
4. Apply System.out::println only if ResultOrError has a result

It operates like [ResultOrError](https://github.com/aergoio/heraj/wiki/ResultOrError). A difference is that function chain of ResultOrErrorFuture is callback chain. So the function chain of above examples would not be executed if future target isn't completed. Of source above examples will be executed since future target is completed immediately.

```java
import static hera.api.tupleorerror.FunctionChain.fail;
import static hera.api.tupleorerror.FunctionChain.success;

public static void main(String[] args) {
  ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> {
    try {
      Thread.sleep(50000L);
    } catch (InterruptedException e) {
      e.printStackTrace();
    }
    return success(3);
  });
  ResultOrErrorFuture<Boolean> chain = future.map(Object::toString).map(String::length)
      .filter(l -> l < 2).ifPresent(System.out::println);
  ResultOrError result = chain.get(); // returns after 5 seconds
}
```
A function chain of above examples will be executed after 5 seconds sleep. So, it prints result after 5 seconds.

Like ResultOrError, if any of an error occurs function chain step, ResultOrErrorFuture will have an exception describing an error.
eg.
```java
import static hera.api.tupleorerror.FunctionChain.fail;
import static hera.api.tupleorerror.FunctionChain.success;

public static void main(String[] args) {
  ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> success("string"));
  ResultOrErrorFuture<Boolean> chain = future.map(Integer::parseInt).map(Object::toString).map(String::length)
      .filter(l -> l > 2).ifPresent(System.out::println);
  ResultOrError result = chain.get(); // returns immediately, hold an exception
}
```
Since "string" can't be parsed to integer, future.map(Integer::parseInt) will fail. So all of the following function chain will be not invoked asynchronously. A return value of chain.get() would have not result but an exception.

## Supply

To supply ResultOrErrorFuture, use following methods:
```java
import static hera.api.tupleorerror.FunctionChain.fail;
import static hera.api.tupleorerror.FunctionChain.success;

public static void main(String[] args) {
  ResultOrErrorFuture<Integer> successFuture = ResultOrErrorFutureFactory.supply(() -> success(3));
  ResultOrErrorFuture<Integer> failureFuture = ResultOrErrorFutureFactory.supply(() -> fail(new UnsupportedOperationException());
  ResultOrErrorFuture emptyFuture = ResultOrErrorFutureFactory.supplyEmptyFuture();
}
```

## Methods

ResultOrErrorFuture provides following methods
* [get](#get)
* [complete](#complete)
* [ifPresent](#ifPresent)
* [filter](#filter)
* [map](#map)
* [flatMap](#flatMap)

### get

It's get method of java future. But unlike java future, ResultOrErrorFuture doesn't return template value but ResultOrError holding template value.
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> success(3));
ResultOrError<Integer> result = future.get();
Integer val = result.getResult(); // return 3
```

### complete
It can complete with a ResultOrError.
```java
ResultOrErrorFuture<Integer> emptyFuture = ResultOrErrorFutureFactory.supplyEmptyFuture();
emptyFuture.complete(success(3));
ResultOrError<Integer> result = emptyFuture.get();
Integer val = result.getResult(); // return 3
```
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> {
  try {
    Thread.sleep(100000L); // 10 seconds
  } catch (InterruptedException e) {
    e.printStackTrace();
  }
  return success(3);
});
future.complete(success(5));
ResultOrError<Integer> result = future.get();
Integer val = result.getResult(); // return 5 immediately
```

### ifPresent
It invokes provided consumer if result is present. If does not invoke provided consumer if no result present.
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> success(3));
future.ifPresent(v -> System.out.println(v.intValue())); // print 3 asynchronously
ResultOrError<Boolean> resultOrError = future.get();
boolean result = resultOrError.getResult(); // returns true
```
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> fail(new UnsupportedOperationException());
future.ifPresent(v -> System.out.println(v.intValue())); // does not print 3 asynchronously
ResultOrError<Boolean> resultOrError = future.get();
boolean result = resultOrError.getResult(); // throws UnsupportedOperationException
```

### filter
If a result satisfies filter, return ResultOrErrorFuture holding origin value. If a result doesn't satisfy filter, return ResultOrErrorFuture holding an exception describing no value present. It doesn't invoke predicate when there is no result.
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> success(3));
ResultOrErrorFuture<Integer> filtered = future.filter(v -> v >= 3); // run asynchronously
ResultOrError<Integer> result = filtered.get();
Integer val = result.getResult(); // returns 3
```
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> success(3));
ResultOrErrorFuture<Integer> filtered = future.filter(v -> v < 2); // run asynchronously
ResultOrError<Integer> result = filtered.get();
Integer val = result.getResult(); // throws an exception describing filtering
```
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> fail(new UnsupportedOperationException());
ResultOrErrorFuture<Integer> filtered = future.filter(v -> v >= 3); // run asynchronously
ResultOrError<Integer> result = filtered.get();
Integer val = result.getResult(); // throws UnsupportedOperationException
```

### map
It invokes provided function if value is present. Otherwise, throws exception it has. It takes function whose return value is plain type.
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> success(3));
ResultOrErrorFuture<String> filtered = future.map(Object::toString); // run asynchronously
ResultOrError<String> result = filtered.get();
String val = result.getResult(); // returns "3"
```
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> fail(new UnsupportedOperationException());
ResultOrErrorFuture<String> filtered = future.map(Object::toString); // doesn't invoked since it has an error
ResultOrError<String> result = filtered.get();
String val = result.getResult(); // throws exception
```

### flatMap
It invokes provided function if value is present. Otherwise, throws exception it has. It takes function whose return value is ResultOrErrorFuture type.
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> success(3));
ResultOrErrorFuture<Integer> next = future.flatMap(v -> ResultOrErrorFutureFactory.supply(() -> success(v + 2)))
ResultOrError<Integer> result = next.get();
Integer val = result.getResult(); // returns 5
```
```java
ResultOrErrorFuture<Integer> future = ResultOrErrorFutureFactory.supply(() -> fail(new UnsupportedOperationException());
ResultOrErrorFuture<Integer> next = future.flatMap(v -> ResultOrErrorFutureFactory.supply(() -> success(v + 2)))
ResultOrError<Integer> result = next.get();
Integer val = result.getResult(); // throws UnsupportedOperationException
```
