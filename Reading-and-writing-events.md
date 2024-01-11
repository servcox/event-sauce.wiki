# Introduction
Following what you'd expect from event sourcing, Event-Sauce immutable stores events, grouped by aggregates. Projections (aggregates) can be created and have events written to them. They can't be deleted, but they can be archived to "make them go away" without actually deleting them.

Before you get started, make sure you're up to speed with the basics of event sourcing, as it's assumed knowledge here.

# Defining events
What things happen that you want to record? Create classes or structs for those (we recommend `readonly record structs`, but anything should work. The only things to keep in mind is that they must be serializable by `System.Text.Json` and must extend the field-less interface `IEventPayload`.

```c#
public readonly record struct CakeBaked : IEventPayload;
public readonly record struct CakeIced(String Color) : IEventPayload;
public readonly record struct CakeCut(Int32 Slices) : IEventPayload;
```

Once you have your events, instantiate the event store like this:
```c#
var eventStore = new EventStore(connectionString: "UseDevelopmentStorage=true;", containerName: "EventSauce", aggregateName: "CAKE");
```
This is thread-safe, and for the sake of performance, you should treat this as a singleton. 

Once done you create a stream and raise events like so:
```c#
var aggregateId = Guid.NewGuid().ToString("N");
await store.WriteEvent(aggregateId, new CakeBaked());
await store.WriteEvent(aggregateId, new CakeIced("BLUE"));
await store.WriteEvent(aggregateId, new CakeCut(3));
```

You can also atomically raise an array of events. 

And finally, read events back like here:
```c#
foreach (var slice in await store.ListSlices())
{
    foreach (var evt in await store.ReadEvents(slice.Id))
    {
        Console.WriteLine($"{evt.Type}: {evt.Payload}");
    }
}
```
If you're projecting these events yourself you can pass position parameters to ReadEvents to only read new events.
