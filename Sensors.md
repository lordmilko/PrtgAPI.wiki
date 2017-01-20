## C&#35;

Sensors can be retrieved from a PRTG Server via the `GetSensors` method
```c#
var sensors = client.GetSensors();
```

Sensors of a specific status can be requests. `GetSensors` supports `params`, allowing you to specify multiple sensor statuses by adding a comma.
```c#
var sensors = client.GetSensors(SensorStatus.Warning, SensorStatus.Down);
```

If you wish to filter to sensors that meet certain search criteria you can specify a `Property` to filter on using one of several overloads

```c#
//Get sensors whose names match "Ping"
var sensors = client.GetSensors(Property.Name, "Ping");
```
```c#
//Get sensors whose device name contains "dc"
var sensors = client.GetSensors(Property.Device, FilterOperator.Contains, "dc");
```
Filters are implemented internally via the `SearchFilter` class. One or more `SearchFilter` objects can be specified to filter on multiple properties
```c#
//Get all Ping sensors for devices whose name contains "dc" on the Perth Office probe.
var filters = new[]
{
    new SearchFilter(Property.Type, "ping"),
    new SearchFilter(Property.Device, FilterOperator.Contains, "dc"),
    new SearchFilter(Property.Probe, "Perth Office")
};

var perthDCPingSensors = client.GetSensors(filters);
```

## PowerShell