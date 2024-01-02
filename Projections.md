# Introduction
Whilst it's fun to store events and all, they're not particularly useful for querying. You probably want to project those events into records that you can sanely query. Now, you might choose to do that yourself by calling `ReadEvents`, or you might choose to use the build-in projections.

# Defining a projection
Defining a projection is straightforward. Just create a `class` or `record` like this:
```c#
public record Cake
{
    public String Id { get; set; }
    public Int32 Slices { get; set; }
    public String Color { get; set; }
    public DateTime LastUpdatedAt { get; set; }
}
```
Note that it cannot be a `struct` or `record struct` as it will be mutated in the page.

So how do the events get mapped into the projection? You define that when instantiating the EventStore, like this:
```c#
var store = new EventStore(connectionString, cfg => cfg
    .RefreshProjectionsAfterWriting()
    .DefineProjection<Cake>(streamType: "CAKE", version: 1, builder => builder
        .OnCreation((projection, id) => projection.Id = id)
        .OnEvent<CakeIced>((projection, body, evt) => projection.Color = body.Color)
        .OnEvent<CakeCut>((projection, body, evt) => projection.Slices += body.Slices)
        .OnUnexpectedEvent((projection, evt) => Console.Error.WriteLine($"Unexpected event ${evt.Type} encountered")) // Called for any event that doesn't have a specific handler
        .OnAnyEvent((projection, evt) => projection.LastUpdatedAt = evt.CreatedAt) // Called for all events - expected and unexpected
        .Index(nameof(Cake.Color), projection => projection.Color)
    )
);
```

`OnCreation` is called when the projection is first instantiated. At this point the projection us using whatever defaults you've set in the step above, however, you might want to map the `streamId` using something like `.OnCreation((projection, id) => projection.Id = id)`

`OnEvent<CakeIced>` is called when a specific event is raised in the stream. `.OnEvent<CakeIced>((projection, body, evt) => projection.Color = body.Color)` records the latest icing color, for instance;

Let's say that you're either not interested in a particular event, or maybe an event is created by someone else's code and we don't know about it. Either way, we can detect when that occurs by listening on `OnUnexpectedEvent`. It's a good idea to raise a warning here so that you can detect when you've done a dumb.

`OnAnyEvent` is called when either an expected or unexpected event is called. It's really useful for recording when something is last updated.

Finally `Index` tells Event-Source when there's a field you want to query on. If you don't have an index, you can't query it later.

# When are projections created/updated
Projections are created and updated when:
* Events are written if `RefreshProjectionsAfterWriting` is enabled
* A projection is being read (but not listed) if `RefreshProjectionBeforeReading` is enabled.
* At startup, if `RefreshProjectionsOnStartup` is enabled.
* The automatic projection refresh timer elapses (if `RefreshProjectionsEvery` is enabled)
* When manually calling `RefreshProjections(streamId)` for a specific stream, or `RefreshAllProjections()` for all projected streams

If you don't refresh your projection using one of these methods, the index won't be updated, and `ListProjections` will be using old data.

# What if I change the projection?
If you add, change, or remove a field from a projection Event-Source will automatically create a new projection. That is, you won't get any broken projections. It won't know about the change if you just change the projection builder configuration. To create a new projection at that point you'll need to increment the version in the definition. It's a good idea to use `RefreshProjectionsEvery` to update projections accordingly.

# Reading projections
You can read a specific projection using `ReadProjection`, or multiple using `ListProjections`. `ListProjections` has a primitive filtering mechanism that lets you filter on fields that you defined an index for.