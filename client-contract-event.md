# Contract event

In aergo smart contract, there is an event in contract execution.

eg.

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

You can receive an event using sdk with filtering.

## Building event filter

we provide an detailed filter. It can be used in several use case. Note that all the event fields are applied in intersection.

```java
// when filtering an event with name = 'event1' and args = [ "arg1", 333 ]
// between block 300 ~ 400
ContractAddress contract = "...";
EventFilter filter = EventFilter.newBuilder(contract)
    .eventName("event1")
    .args(asList(new Object[]{ "arg1", 333}))
    .fromBlockNumber(300L)
    .toBlockNumber(400L)
    .build();

// when filtering an event with name = 'event1' and args = [ "arg1", 333 ]
// from the recent block to 100 block backwardly
ContractAddress contract = "...";
EventFilter filter = EventFilter.newBuilder(contract)
    .eventName("event1")
    .args(asList(new Object[]{ "arg1", 333}))
    .recentBlockCount(100);
    .build();

// when showing all the event of special address
// from the recent block to 100 block backwardly
ContractAddress contract = "...";
EventFilter filter = EventFilter.newBuilder(contract)
    .recentBlockCount(100);
    .build();
```

## List events

List events show an event with filtered.

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// build some filter
EventFilter filter = ...;

// show events
List<Event> events = aergoClient.getContractOperation().listEvents(filter);

// close client
client.close();
```

## Subscribe event

You can subscribe event in real time.

```java
// build client
AergoClient aergoClient = new AergoClientBuilder()
    .withEndpoint("localhost:7845")
    .build();

// build some filter
// note that when subscribing event, you have to set recentBlockCount
EventFilter filter = EventFilter.newBuilder(contract)
    .eventName("event1")
    .args(asList(new Object[]{ "arg1", 333}))
    .recentBlockCount(100);
    .build();

// subscribe event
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
}););

// unsubscribe event
subscription.unsubscribe();

// close client
client.close();
```