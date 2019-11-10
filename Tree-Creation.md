### Contents
* [Object Model](Tree)
* [[Tree Creation]]
    * [C#](#c)
        * [Automatic](#automatic)
        * [Manual](#manual)
        * [Progress](#progress)
    * [PowerShell](#powershell)
        * [Automatic](#automatic-1)
        * [Manual](#manual-1)
* [[Tree Manipulation]]

## C#

### Automatic

The tree of a PRTG Object can be retrieved via the `GetTree` method.

```c#
//Model the tree of the object with ID 1
var tree = client.GetTree(1);
```
```c#
//Model the tree of a specified device
var tree = client.GetTree(device);
```

`GetTree` automatically traverses all descendants of the specified object, constructing `PrtgNode` objects for each item encountered. For large PRTG Trees, this can potentially be quite time consuming. Progress can be monitored by implementing a custom [`ITreeProgressCallback`](#progress).

### Manual

For creating PRTG Trees for rearranging PRTG Objects, PrtgAPI provides two mechanisms for creating arbitrary `PrtgNode` objects

* `PrtgNode` factory methods
* `PrtgNodeFactory` instance methods

Similar to the `Expression` class in `System.Linq.Expressions`, `PrtgNode` serves as both the base class of all PRTG node types but also defines static factory methods that can be used for generating a new instance of a node type from a specified `ITreeValue` and optional children.

```c#
//Construct a tree where the sensor with ID 2002 is a child of the device with ID 1001
var device = client.GetDevice(1001);
var sensor = client.GetSensor(2002);

var node = PrtgNode.Device(device,
    PrtgNode.Sensor(sensor)
);
```

`PrtgNodeFactory` is similar to the `SyntaxFactory` class found in Roslyn. It is a completely separate type from the more familiar `PrtgNode` type and is capable of executing API requests *and* constructing `PrtgNode` objects for you, all in one go.

```c#
//Construct a tree where the sensor with ID 2002 is a child of the device with ID 1001
var factory = new PrtgNodeFactory(client);

var node = factory.Device(1001,
    factory.Sensor(2002)
);
```

If you wish to retrieve and encapsulate multiple objects at once, `PrtgNodeFactory` defines simple `Property, object` overloads for filtering objects by a specified value.

```c#
//Create SensorNode objects for all sensors named "Ping"
var node = factory.Sensors(Property.Name, "Ping");
```

`PrtgNodeFactory` methods *always* return at least one object. Methods that retrieve a single object (`Sensor`, `Device`, `Group`, etc) assert that *only* one object was found, similar to how their equivalent methods on `PrtgClient` perform (`GetSensor`, `GetDevice`, etc).

For methods that perform more advanced filtering that could potentially return a collection of objects, `PrtgNodeFactory` simply asserts that *at least one* object was returned. This behavior protects you against creating a tree where mandatory nodes are actually missing.

### Progress

Constructing a `PrtgNode` tree from an entire PRTG Object hierarchy can be an extremely time consuming progress. You can monitor the progress of this process however by defining a custom *progress callback* for retrieving notifications of progress as PrtgAPI traverses the tree. This is done by defining an implementation of an `ITreeProgressCallback`.

`ITreeProgressCallback` defines four members that must be implemented by your type

| Name               | Description |
| ------------------ | ----------- |
| `DepthManager`     | Tracks the depth at which PrtgAPI has traversed and makes adjustments to the progress output device as required |
| `OnLevelBegin`     | Called when a new level has begun, specifying the level we're now at and information about the object whose children we'll be retrieving |
| `OnLevelWidthKnown`| Called when the total number of items that exist at the current level is finally known |
| `OnProcessValue`   | Called when the next object at the current level is to be processed                    |

To understand how these members work, we can examine the implementation that PrtgAPI uses for displaying progress in PowerShell (found in cmdlets such as `Get-PrtgTree` and `Show-PrtgTree`).

For receiving notice of progress, we define a type `PowerShellTreeProgressCallback`. Whenever we traverse to a new level, we'd like to show [a slightly more indented level of progress](Progress). When we leave a level, we want that level's progress bar to disappear. In order to achieve this, we do the following

* We define a custom implementation of `DepthManager`, `PowerShellDepthManager`.
    * Whenever a new level is entered, we add a new `ProgressRecord` to an internal *progress stack* that PrtgAPI normally only uses when piping one cmdlet to another (e.g. `Get-Probe | Get-Group`). This has the effect of showing the contents of the current level as more indented than the previous level
    * When a level is exited, we remove the last `ProgressRecord` that was created from the *progress stack*, resulting in the most indented level completing itself and disappearing from view
* When a new level has begun, our `OnBeginLevel` sets the contents of the latest `ProgressRecord` and instructs the PowerShell engine to display the contents of the record
* Whenever a new record at the current level is processed, `OnProcessValue` updates the display of the current `ProgressRecord` to indicate our progress so far
* When we actually know the width of the current level, `OnLevelWidthKnown` sets a `TotalRecords` property of our internal `ProgressManager` so it has the information it needs to display the total number of records processed properly when `OnProcessValue` is called