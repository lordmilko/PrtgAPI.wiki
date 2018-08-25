### Contents
* [C#](#c)
    * [Basic Requests](#basic-requests)
    * [Advanced Filtering](#advanced-filtering)
* [PowerShell](#powershell)
    * [Basic Requests](#basic-requests-1)
    * [Advanced Filtering](#advanced-filtering-1)

## C&#35;

### Basic Requests

Devices can be retrieved from a PRTG Server via the `GetDevices` method

```c#
var devices = client.GetDevices();
```

If you wish to filter for devices that meet certain search criteria you can specify a `Property` to filter on using one of several overloads

```c#
//Get devices whose name match "dc-1"
var devices = client.GetDevices(Property.Name, "dc-1");
```
```c#
//Get devices under probes whose name contains "office"
var devices = client.GetDevices(Property.Probe, FilterOperator.Contains, "office");
```

Queries can also be specified via LINQ style query expressions, allowing high performance queries to be executed via dynamically generated request parameters.

```c#
var names = client.QueryDevices(d => d.Host.Contains("192.168"))
                  .Select(d => d.Name)
                  .Take(20);
```

For more information on using LINQ style queries, see [Queries](Requests#query).

When retrieving a particular device you insist should exist, it is possible to use the singular `GetDevice` method, returning a single `Device` rather than a `List<Device>` as with `GetDevices`.

```c#
var device = client.GetDevice(1234);
```

If a device with the specified object ID cannot be found (or somehow *multiple* objects were found) `GetDevice` will throw an `InvalidOperationException`. If you are not sure whether a device exists, you should use `GetDevices` instead and check for the presence of any results.

```c#
var device = client.GetDevices(Property.Id, 1234).FirstOrDefault();

if (device != null)
    Console.WriteLine($"Found device {device}!");
```

### Advanced Filtering

Filters are implemented internally via the `SearchFilter` class. One or more `SearchFilter` objects can be specified to filter on multiple properties.

```c#
//Get all devices with more than 10 sensors in New York whose host address
//contains "192.168"
var filters = new[]
{
    new SearchFilter(Property.TotalSensors, FilterOperator.GreaterThan, 10),
    new SearchFilter(Property.Location, FilterOperator.Contains, "New York"),
    new SearchFilter(Property.Host, FilterOperator.Contains, "192.168")
};

var devices = client.GetDevices(filters);
```

`GetDevices` can be used in conjunction with other methods in order to chain results together.

```c#
//Get all sensors for all devices that have the "chicago" tag
var sensors = client.GetDevices(Property.Tags, FilterOperator.Contains, "chicago").SelectMany(
    device => client.GetSensors(Property.ParentId, device.Id)
);
```

## PowerShell

### Basic Requests

Devices can be retrieved with PowerShell via the `Get-Device` cmdlet. (Note: for complete instructions on using `Get-Device`, please see `Get-Help Get-Device`)

```powershell
C:\> Get-Device

Name                Id      Status      Group           Probe
----                --      ------      -----           -----
exch1               2061    Up          Windows         London Office
sql1                2070    Up          Servers         Local Probe
wsus1               2077    Down        Servers         Local Probe
```

PrtgAPI automatically formats `Device` objects in a table, displaying the most relevant properties. To view all properties of devices, pipe your devices to `Format-List`

Get all devices named "dc1" (case insensitive)

```powershell
C:\> Get-Device dc1

Name                Id      Status    Host      Group           Probe
----                --      ------    ----      -----           -----
dc1                 2001    Up        10.0.0.1  Servers         Local Probe
```

Wildcards can also be used

```powershell
Get-Device *dc*
```

`Get-Device` can filter on a number of properties, including `-Host`, `Id` and `Tags`

```powershell
C:\> Get-Device -Host 192*,172*
```
```powershell
C:\> Get-Device -Id 2197

Name                Id      Status    Host            Group           Probe
----                --      ------    ----            -----           -----
app1                2197    Up        app1.lab.local  Servers         Local Probe
```

```powershell
# Get all devices containing the C_OS_WIN tag
Get-Device -Tags C_OS_WIN
```

When filtering by tags, PrtgAPI provides two parameters that can be used
* `-Tags`: Filter for objects that contain *all* specified tags
* `-Tag`: Filter for objects that contain *any* specified tags

```powershell
# Get all devices in Manhattan, New York
Get-Device -Tags ny,manhattan

# Get all Manhattan and Queens devices
Get-Device -Tag manhattan,queens
```

`Get-Device` accepts a both `Group` and `Probe` objects via the pipeline. When an object is piped to `Get-Device`, the object is used as a filter in conjunction with any other filters that may be specified

```powershell
Get-Probe micro* | Get-Device
```
```powershell
Get-Group | Select -First 1 | Get-Device *dc*
```

For device properties that are not explicitly defined as parameters on `Get-Device`, these properties can still can be specified as *dynamic parameters*

```powershell
# Get all devices that are the first or second object under their parent
Get-Device -Position 1,2
```

Cmdlet parameters that are typically used for accepting pipeline input (e.g. `-Group`) can also be used for filtering by a single object name

```powershell
# Get all devices under all groups whose name includes "vmware"
Get-Device -Group *vmware*
```

### Advanced Filtering

To filter by custom fields the `New-SearchFilter` cmdlet can be used (alias: `flt`).

```powershell
flt location contains "new york" | Get-Device
```

When chaining results, consider whether your results could be acquired quicker by constructing an array of filters containing the criteria you are after; i.e. you do not need to ask for probe and group objects before devices if you know the name of the probes and groups you'd like to find devices under.

For more information on `New-SearchFilter` see [[Filters]]

`Device` objects can also be used as the input to cmdlets (including cmdlets retrieving sensors and manipulating state). For more information see the _See Also_ section below.

Note that PrtgAPI implements special traversal behavior when requesting child devices belonging to group objects. For more information, see [Group Recursion](Groups#group-recursion-1).

## See Also

* [[State Manipulation]]
* [[Sensors]]
* [[Groups]]
* [[Probes]]
* [[Objects]]
* [[Filters]]
* [[Object Creation]]