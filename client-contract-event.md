# Contract event

Assume you have following lua smart contract

```lua
function constructor(key, arg1, arg2)
  if key ~= nil then
    system.setItem(key, {intVal=arg1, stringVal=arg2})
  end
end

function set(key, arg1, arg2)
  -- this is an event
  contract.event("set", key, arg1, arg2)
  system.setItem(key, {intVal=arg1, stringVal=arg2})
end

function get(key)
  return system.getItem(key)
end

abi.register(set, get)
```

## Building event filter

```java
// target contract
ContractAddress contract = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

// when filtering an event with name = 'set' and args = [ "arg1", 333 ]
// between block 300 ~ 400
EventFilter filter = EventFilter.newBuilder(contract)
    .eventName("set")
    .args(asList(new Object[] {"arg1", 333}))
    .fromBlockNumber(300L)
    .toBlockNumber(400L)
    .build();

// when filtering an event with name = 'set' and args = [ "arg1", 333 ]
// from the recent block to 100 block backwardly
EventFilter filter2 = EventFilter.newBuilder(contract)
    .eventName("set")
    .args(asList(new Object[] {"arg1", 333}))
    .recentBlockCount(100)
    .build();

// when showing all the event of special address
// from the recent block to 100 block backwardly
EventFilter filter3 = EventFilter.newBuilder(contract)
    .recentBlockCount(100)
    .build();
```

## List events

List events show an event with filtered.

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// target contract
ContractAddress contract = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

// build some filter
EventFilter filter = EventFilter.newBuilder(contract)
    .recentBlockCount(100)
    .build();

// show events
List<Event> events = aergoClient.getContractOperation().listEvents(filter);

// close client
aergoClient.close();
```

## Subscribe event

You can subscribe event in real time.

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// target contract
ContractAddress contract = ContractAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");

// build some filter
// note that when subscribing event, you have to set recentBlockCount
EventFilter filter = EventFilter.newBuilder(contract)
    .eventName("set")
    .args(asList(new Object[] {"arg1", 333}))
    .recentBlockCount(100)
    .build();

// subscribe events
Subscription<Event> subscription = aergoClient.getContractOperation().subscribeEvent(filter, new StreamObserver<Event>() {

  @Override
  public void onNext(Event value) {
    System.out.println("Received event: " + value);
  }

  @Override
  public void onError(Throwable t) {
    System.out.println("Received event error: " + t);
  }

  @Override
  public void onCompleted() {
    System.out.println("Event finished");
  }
});

// unsubscribe event
subscription.unsubscribe();
```
