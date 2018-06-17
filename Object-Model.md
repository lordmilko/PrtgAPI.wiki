***Note: This article describes features that are currently in development, and may not fully apply to the currently released version***

In PrtgAPI, objects returned from PRTG Servers including logs, sensors, channels and notification triggers are modeled within a type hierarchy, based on what the object is and how the object identifies itself.

There are two types of objects that can be returned by a PrtgAPI request:
* *Nodes* of the PRTG Network Monitor tree hierarchy
* *Models* used to encapsulate miscellaneous points of data

*Nodes* represent "true objects" that exist within PRTG, including logs, sensors, channels and notification triggers, whereas *Models* represent more miscellaneous items, such as sensor totals, supported notification trigger types and system status reports.

## Core Interfaces

*Nodes* are modeled within PrtgAPI using the `IObject` interface

An `IObject` represents an *abstract object* of an *unspecified type*. `IObject` should be thought of being an *abstract interface*, defined as follows

```c#
// Not valid C#
abstract interface IObject<IdentifierName>
{
    string Name { get; set; }

    int <IdentifierName> { get; set; }
}
```

In reality, due to limitations of the C# type system the interface is *not* generic, and there is *no* enforcement that an identifier name be specified. Rather, instead of implementing `IObject` directly, PrtgAPI defines several *sub-interfaces* that *implement* the identifier required by `IObject`, which are then consumed by real objects such as sensors and devices

```c#
interface IPrtgObject : IObject
{
    int Id { get; set }
}

class Sensor : IPrtgObject
{
    ...
}
```

In order to retrieve the identifier of an unspecified `IObject` instance, PrtgAPI defines a `GetId` extension method on `IObject` that can be used to lookup the identifier of any `IObject` instance supported by PrtgAPI.

PrtgAPI defines three *categories* of object that implement the `IObject` interface

* `IPrtgObject`
* `ISubObject`
* `IEventObject`

### IPrtgObject

Objects of type `IPrtgObject` are the first class citizens of PRTG. These objects have a *universally unique identifier* within your PRTG system. With each new object that is created, the object ID counter continues to grow.

Examples of types that implement `IPrtgObject` include
* Sensors
* Notification Actions
* Schedules

### ISubObject

`ISubObject` types are second class citizens. These types cannot exist on their own, but rather must exist as a "child" (or *sub-object*) of a uniquely identifiable `IPrtgObject`. The identifier of an `ISubObject` will generally only uniquely identify it within the `ISubObjects` *of that type* under the parent object.

Examples of types that implement `ISubObject` include
* Channels
* Notification Triggers

### IEventObject

`IEventObject` types represent events that have occurred to an `IPrtgObject` *but do not have a unique identifier of their own*. Given two `IEventObject` objects of the same type, describing the same event that happened at the same time, there is no way to tell whether the event did in fact occur twice without counting the occurrences within the source data that was returned from PRTG.

Examples of types that implement `IEventObject` include
* Logs
* Modification Events
* Sensor History