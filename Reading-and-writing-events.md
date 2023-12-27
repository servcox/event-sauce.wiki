# Introduction
Following what you'd expect from event sourcing, Event-Sauce immutable stores events, grouped by streams. Streams can be created and have events written to them. They can't be deleted, but they can be archived to "make them go away" without actually deleting them.

Before you get started, make sure you're up to speed with the basics of event sourcing, as it's assumed knowledge here.

# Defining events
What things happen that you want to record? Create classes or structs for those (we recommend `readonly record structs`, but anything should work. The only things to keep in mind is that they must implement the empty interface `IEventBody`, and they must be serializable by `System.Text.Json`.

```c#
public readonly record struct BakedCake : IEventBody;
public readonly record struct IcedCake(String Color) : IEventBody;
public readonly record struct CutCake(Int32 Slices) : IEventBody;
```

Once you have your events, instantiate the event store like this:
```c#
var eventStore = new EventStore("=== connection string goes here ===");
```
This is thread-safe, and for the sake of performance, you should treat this as a singleton. 

Once done you create a stream and raise events like soL:
```c#
var streamType = "CAKE";
var streamId = Guid.NewGuid().ToString();
var userId = Guid.NewGuid().ToString();
await eventStore.CreateStream(streamId, streamType);
await eventStore.WriteEvents(streamId, new BakedCake(), userId);
await eventStore.WriteEvents(streamId, new IcedCake("BLUE"), userId);
await eventStore.WriteEvents(streamId, new CutCake(3), userId);
```

You can also atomically raise an array of events. 

You can get a list of streams you've already created like so:
```c#
foreach (var stream in eventStore.ListStreams(streamType)) Console.WriteLine(stream.Id);
```

And finally, read events back like here:
```c#
var minVersion = 0; // <== Can pick a greater version to only read new events
foreach (var evt in eventStore.ReadEvents(streamId, minVersion)) Console.WriteLine(evt.Version + ": " + evt.Body);
```
Pay particular attention to the `minVersion` field! If you're projecting these events yourself you should use to retrieve only new events.
