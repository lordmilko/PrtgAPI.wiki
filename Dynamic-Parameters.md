### Contents
* [Overview](#overview)
* [C#](#c)
    * [Introduction](#introduction)
    * [Accessing Parameters](#accessing-parameters)
    * [Targets](#targets)
    * [Adding Parameters](#adding-parameters)
* [PowerShell](#powershell)

## Overview

***From PrtgAPI 0.8.2***

PRTG supports the creation of a wide variety of objects. While PrtgAPI natively supports many of these object types, for others (such as sensors) it is impractical to include native support for every single variant available within PRTG from now until forever.

In order to support as many parameter types as possible, PrtgAPI supports the creation of *dynamic parameters*, wherein PrtgAPI will interrogate PRTG to determine the components that should be included when attempting to create a certain object type.

## C#

### Introduction

PrtgAPI provides the ability to dynamically create sensor parameters via the `GetDynamicSensorParameters` method

```c#
// Create a set of sensor parameters for creating a VMware Datastore sensor
var parameters = client.GetDynamicSensorParameters(1001, "vmwaredatastoreextern");
```

When creating a set of `DynamicSensorParameters`, two pieces of information must be provided: the ID of a device that supports the specified sensor, and the raw sensor type name. A list of all sensor types currently supported by PRTG can be retrieved via the `GetSensorTypes` method.

```c#
//Retrieve all sensor types whose name or ID contains "vmware"
var vmwareTypes = client.GetSensorTypes().Where(t => t.Id.Contains("vmware") || t.Id.Contains("vmware"));
```

### Accessing Parameters

`DynamicSensorParameters` provide three ways to access the parameters stored within them
* CLR properties
* Indexer
* Dynamic properties

Parameters common to all sensor types (`Name`, `Tags`, `Interval`, etc) are provided as well typed CLR properties

```c#
parameters.Name = "My Cool Sensor";
parameters.Interval = ScanningInterval.FiveMinutes;
```

Parameters that are specific to a particular sensor type can be accessed via an indexer, similar to how you would use a `Dictionary`

```c#
var parameters = client.GetDynamicSensorParameters(2002, "exchangepsdatabase");
parameters["remount"] = 1;
```
Parameters can be accessed from `DynamicSensorParameters` case insensitively. In addition, trailing underscores that may be present on the parameter's internal name do not need to be included when accessing the parameter.

`DynamicSensorParameters` can also be used in conjunction with `dynamic`

```c#
dynamic parameters = client.GetDynamicSensorParameters(2002, "exchangepsdatabase");

parameters.remount = 1;
```

When stored as a `dynamic` it is possible to access all custom parameters of the object as if they were native properties. It is important to note however that the `dynamic` keyword is infectious; anything a `dynamic` touches will also become `dynamic`.

```c#
dynamic parameters = client.GetDynamicSensorParameters(2002, "exchangepsdatabase");

//The "sensors" variable will also be "dynamic"
var sensors = client.AddSensor(2002, parameters);
```

In addition, extension methods (such as LINQ) cannot be used, since the true return type of the method cannot be known at compile time. This can be circumvented by either calling the extension method directly, or by accessing the desired object using an indexer.

```c#
//Will generate a run time exception that List<Sensor> does not have a method First()
var sensors = client.AddSensor(2002, parameters).First();

//No error
var sensors = Enumerable.First(client.AddSensor(2002, parameters));

//No error
var sensors = client.AddSensor(2002, parameters)[0];
```

### Targets

### Adding Parameters

## PowerShell