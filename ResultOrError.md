# ResultOrError

ResultOrError is a functional data structure which stores data. It can be used to build a function chain and a function chain is executed only if no error occurred during a function chain.  
eg.
```java
import static hera.api.tupleorerror.FunctionChain.fail;
import static hera.api.tupleorerror.FunctionChain.success;

public static void main(String[] args) {
  ResultOrError<Integer> intOrError = success(3);
  intOrError.map(Object::toString).map(String::length)
      .filter(l -> l < 2).ifPresent(System.out::println);
}
```
If you are familiar with java 8 Optional, it is easy to understand the operations. Java 8 Optional has a map method and it's executed only if a real value of Optional isn't null. ResultOrError operates very similiary. The above example takes 4 step:
1. Apply Object::toString only if ResultOrError has a result
2. Apply String::length only if ResultOrError has a result
3. Filter a value whose length < 2 if only if ResultOrError has a result
4. Apply System.out::println only if ResultOrError has a result

If any of an error occurs during 4 step, ResultOrError functor will have an exception describing an error.
eg.
```java
import static hera.api.tupleorerror.FunctionChain.fail;
import static hera.api.tupleorerror.FunctionChain.success;

public static void main(String[] args) {
  ResultOrError<String> stringOrError = success("string");
  ResultOrError<Integer> intOrError = stringOrError.map(Integer::parseInt).map(v -> v + 3).filter(v -> v > 10)
  Integer finalValue = intOrError.getResult(); // will throws exception
}
```
Since "string" can't be parsed to integer, stringOrError.map(Integer::parseInt) will throw exception. So all of the following function chain will be not invoked and final statement 'intOrError.getResult()' will throw exception  which the 'Integer::parseInt' throws.

## Supply
To supply ResultOrError, use following methods:
```java
import static hera.api.tupleorerror.FunctionChain.fail;
import static hera.api.tupleorerror.FunctionChain.success;

public static void main(String[] args) {
  ResultOrError<String> resultHolding = success("success");
  ResultOrError<Integer> failureHolding = fail(new UnsupportedOperationException());
}
```

## Methods
ResultOrError provides following methods
* [getResult](#getResult)
* [hasResult](#hasResult)
* [getError](#getError)
* [hasError](#hasError)
* [ifPresent](#ifPresent)
* [filter](#filter)
* [map](#map)
* [flatMap](#flatMap)
* [orElse](#orElse)
* [orElseGet](#orElseGet)
* [getOrThrows](#getOrThrows)

### getResult
It returns current result value if present. Otherwise, throws exception it has.
```java
ResultOrError<Integer> intOrError = success(3);
Integer val = intOrError.getResult(); // returns 3
```
```java
ResultOrError<Integer> intOrError = fail(new UnsupportedOperationException());
Integer val = intOrError.getResult(); // throws UnsupportedOperationException
```

### hasResult
It returns true if present. Otherwise, return false.
```java
ResultOrError<Integer> intOrError = success(3);
boolean hasIt = intOrError.hasResult(); // returns true
```
```java
ResultOrError<Integer> intOrError = fail(new UnsupportedOperationException());
boolean hasIt = intOrError.hasResult(); // returns false
```

### getError
It returns current error value if present. Otherwise, return null.
```java
ResultOrError<Integer> intOrError = fail(new UnsupportedOperationException());
Throwable error = intOrError.getError(); // returns UnsupportedOperationException
```
```java
ResultOrError<Integer> intOrError = success(3);
Throwable error = intOrError.getError(); // returns null
```

### hasError
It returns true value if present. If no error present, returns false.
```java
ResultOrError<Integer> intOrError = fail(new UnsupportedOperationException());
boolean hasError = intOrError.hasError(); // returns true
```
```java
ResultOrError<Integer> intOrError = success(3);
boolean hasError = intOrError.hasError(); // returns false
```

### ifPresent
It invokes provided consumer if result is present. If does not invoke provided consumer if no result present.
```java
ResultOrError<Integer> intOrError = success(3);
intOrError.ifPresent(v -> System.out.println(v.intValue())); // prints 3
```
```java
ResultOrError<Integer> intOrError = fail(new UnsupportedOperationException());
intOrError.ifPresent(v -> System.out.println(v.intValue())); // does not print 3
```

### filter
If a result satisfies filter, return ResultOrError holding origin value. If a result doesn't satisfy filter, return ResultOrError holding an exception describing no value present. It doesn't invoke predicate when there is no result.
```java
ResultOrError<Integer> intOrError = success(3);
ResultOrError<Integer> filtered = intOrError.filter(v -> v >= 3);
Integer val = filtered.getResult(); // returns 3
```
```java
ResultOrError<Integer> intOrError = success(3);
ResultOrError<Integer> filtered = intOrError.filter(v -> v < 3);
Integer val = filtered.getResult(); // throws an exception describing filtering.
```
```java
ResultOrError<Integer> intOrError = fail(new UnsupportedOperationException());
ResultOrError<Integer> filtered = intOrError.filter(v -> v >= 3);
Integer val = filtered.getResult(); // throws UnsupportedOperationException
```

### map
It invokes provided function if value is present. Otherwise, throws exception it has. It takes function whose return value is plain type.
```java
ResultOrError<Integer> intOrError = success(3);
ResultOrError<String> mapped = intOrError.map(Object::toString);
String val = mapped.getResult(); // returns "3"
```
```java
ResultOrError<Integer> intOrError = fail(new UnsupportedOperationException());
ResultOrError<String> mapped = intOrError.map(Object::toString);
String val = mapped.getResult(); // throws UnsupportedOperationException
```

### flatMap
It invokes provided function if value is present. Otherwise, throws exception it has. It takes function whose return value is ResultOrError type.
```java
ResultOrError<Integer> intOrError = success(3);
ResultOrError<String> flatMapped = intOrError.flatMap(v -> success(v.toString()));
String val = flatMapped.getResult(); // returns "3"
```
```java
ResultOrError<Integer> intOrError = fail(new UnsupportedOperationException());
ResultOrError<String> flatMapped = intOrError.flatMap(v -> success(v.toString()));
String val = flatMapped.getResult(); // throws UnsupportedOperationException
```

### orElse
If an result is present, returns it. Otherwise, returns an value passed by.
```java
ResultOrError<Integer> intOrError = success(3);
Integer val = intOrError.orElse(4); // returns 3
```
```java
ResultOrError<Integer> intOrError = fail(new UnsupportedOperationException());
Integer val = intOrError.orElse(4); // returns 4
```

### orElseGet
If an result is present, returns it. Otherwise, returns an value passed by. It's similar with `orElse`. Only difference is it takes `Supplier`.
```java
ResultOrError<Integer> intOrError = success(3);
Integer val = intOrError.orElse(() -> 4); // returns 3
```
```java
ResultOrError<Integer> intOrError = fail(new UnsupportedOperationException());
Integer val = intOrError.orElse(() -> 4); // returns 4
```

### getOrThrows
It returns current result value if present. Otherwise throws Exception passed by.
```java
ResultOrError<Integer> intOrError = success(3);
Integer val = intOrError.getOrThrows(() -> new UnsupportedOperationException())); // returns 3
```
```java
ResultOrError<Integer> intOrError = fail(new IllegalStateException());
Integer val = intOrError.getOrThrows(() -> new UnsupportedOperationException())); // throws UnsupportedOperationException
```
