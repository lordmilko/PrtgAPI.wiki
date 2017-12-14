### Contents
* [Create Sensor Factory Definitions](#create-sensor-factory-definitions)
    * [Basic Usage](#basic-usage)
    * [Custom Expressions](#custom-expressions)
    * [Aggregation](#aggregation)
    * [Finalizers](#finalizers)
    * [Examples](#examples)
* [Get Sensor Factory Sources](#get-sensor-factory-sources)

## Create Sensor Factory Definitions

PrtgAPI can assist in the creation of complex sensor factories via the `New-SensorFactoryDefinition` cmdlet.

`New-SensorFactoryDefinition` can be used to automatically create channel definition records for a collection of PRTG Sensors.

### Basic Usage

At a minimum `New-SensorFactoryDefinition` requires two arguments: a script block for determining the channel name, and the channel ID to use for all channels in the definition.

```powershell
# Create a sensor factory for all CPU Load sensors using the "Total" channel (ID: 0)
C:\> Get-Sensor -Tags wmicpuloadsensor | New-SensorFactoryDefinition { $_.Device } 0

#1:dc1
channel(1001,0)
#2:exch1
channel(2003,0)
#3:dc2(1004,0)
...
```

You can also inject your definition straight into an existing sensor using `Set-ObjectProperty`

```powershell
# Get the sensor factory sensor
$factory = Get-Sensor -Id 3045

# Create the sensor factory definition. If you need to execute New-SensorFactoryDefinition
# multiple times (see below), you can accumulate the results in an array
$definition = Get-Sensor -Tags wmicpuloadsensor | New-SensorFactoryDefinition { $_.Device } 0

# Update the channel definition
$factory | Set-ObjectProperty ChannelDefinition $definition
```

If you wish to update your definition manually, you can copy your definitions straight onto the clipboard by piping your output to `clip`, making it a lot easier to insert your definition into the PRTG web interface.

```powershell
Get-Sensor -Tags wmicpuloadsensor | New-SensorFactoryDefinition { $_.Device } 0 | clip
```

When creating your sensor factory it is often ideal to sort your sensors before creating your definitions. When using the sensor's Device as the channel name, this can be done quite easily by piping into `|sort Device`

```powershell
Get-Sensor -Tags wmicpuloadsensor | sort Device | New-SensorFactoryDefinition ...
```

If you wish to start at a channel index higher than 1 (for example if you have an aggregation sensor you'll want to insert above) you can specify the `-StartIndex` parameter

```powershell
C:\> Get-Sensor -Tags wmicpuloadsensor { $_.Device} 0 -StartIndex 2

#2:dc1
channel(1001,0)
#3:exch1
channel(2001,0)
...
```
If you wish to specify a custom unit for each channel you can include this in the channel name
```powershell
Get-Sensor -Tags wmicpu* | New-SensorFactoryDefinition { "$($_.Device) [bananas]" } 0
```

Creating horizontal rules with `New-SensorFactoryDefinition` is not supported.

### Custom Expressions

For scenarios in which you may wish to change the the formula used by each channel definition (for example transforming a "percent remaining" value into "percent used") you can specify a custom `-Expression`

```powershell
# Create a sensor factory displaying the amount of "used" memory
# by inverting the "Percent Available Memory" channel (ID: 0)
C:\> $sensors = Get-Sensor -Tags wmimemorysensor
C:\> $sensors | New-SensorFactoryDefinition { $_.Device } -Expression { "100 - $expr" } 0

#1:dc1
100 - channel(1001,0)
#2:exch1
100 - channel(2003,0)
#3:dc2(1004,0)
...
```

When specifying a custom expression, New-SensorFactoryDefinition defines two automatic variables that can be accessed inside of your script block
* `$_` - the current sensor in the pipeline
* `$expr` - the default channel definition/expression

By default, PrtgAPI creates channel definitions in the format *channel(**&lt;sensorId&gt;**, **&lt;channelID&gt;**)*. If you wish to create a sensor factory using sensors requiring different channel IDs (such as if your factory includes sensors of a different type) you can implement custom logic in the `-Expression` script block to determine the channel ID to use.

### Aggregation

To create a channel definition that involves performing mathematical operations across multiple sensor channels the `-Aggregator` parameter can be specified.

```powershell
# Determine the total number of Active Sessions across all terminal servers
C:\> $sensors = Get-Sensor -Tags wmiterminalservice*
C:\> $sensors | New-SensorFactoryDefinition { "Active Sessions" } -Aggregator { "$acc + $expr" } 1

#1:Active Sessions
channel(1001,1) + channel(2002,1) + channel(1010,1) ...
```
```powershell
# Determine the highest CPU Load of all CPU Load sensors
C:\> $sensors = Get-Sensor -Tags wmicpuloadsensor
C:\> $sensors | New-SensorFactoryDefinition { "Highest CPU Load" } -Aggregator { "max($expr,$acc)" } 0

#1:Highest CPU Load
max(channel(1001,0),max(channel(2001,0),max(channel(1010,0),channel(1100,0))))
```

When specifying an aggregator, `New-SensorFactoryDefinition` defines three automatic variables that can be accessed inside of your script block
* `$_` - the current sensor in the pipeline
* `$expr` - the default channel definition/expression of the current sensor
* `$acc` - the accumulator, containing the entire channel definition so far.

When operating in aggregation mode, PrtgAPI will only create a single channel definition for all sensors piped into the cmdlet. To create an aggregation definition as well as definitions for each individual sensor, you can re-run `New-SensorFactoryDefinition` specifying the `StartIndex` parameter

```powershell
C:\> $sensors = Get-Sensor -Tags wmiterminalservice* 
C:\> $sensors | New-SensorFactoryDefinition { $_.Device } 1 -StartIndex 2

#2:ts1
channel(1001,1)
#3:ts2
channel(2002,1)
...
```

As specifying a custom `-Expression` allows you to override the channel ID for individual sensors, it should be generally unnecessary to refer to the raw pipeline input (`$_`) in the aggregation function. If you wish to redefine the expression used in the aggregation, please note that PrtgAPI automatically sets `$acc` to the first sensor's expression. As such, you will not be able to modify its channel ID without an amount of manual checking and intervention.

If you do wish to perform a second level expression modification (beyond the initial modifications in the `-Expression` function) you may wish to ensure that the `-ChannelID` passed to `New-SensorFactoryDefinition` is the right value for the first sensor you pipe in, allowing you to redefine the expression for all subsequent sensors without issue.

### Finalizers

For scenarios requiring post processing actions be performed on accumulated results the `-Finalizer` parameter can be used. `-Finalizer` makes it possible to perform slightly more complex calculations, such as calculating an average

```powershell
C:\> $sensors = Get-Sensor -Tags wmicpuloadsensor
C:\> $sensors | New-SensorFactoryDefinition { "Average CPU Load" } -Aggregator { "$expr + $acc" } -Finalizer { "($acc)/$($sensors.Count)" } 0

#1:Average CPU Load
(channel(1001,0) + channel(2001,0) + channel(1010,0) + channel(1100,0))/4
```

### Examples

Create a sensor factory for displaying the total number of sessions on all servers in a terminal services cluster. Factory will contain four channel types

* Total Sessions - displays total number of sessions across all servers
* TS**xx** Total Sessions - displays total number of sessions on each server
* Total Active Sessions - displays total number of active sessions across all servers
* TS**xx** Active Sessions - displays number of active sessions on each server

#### Requirements

WMI Terminal Services (Win2008+) sensor on each terminal server

#### Assumptions

Servers are named in the format **&lt;client&gt;**-ts-**xx**

```powershell
# Get all the sensors
$servers = Get-Device contoso-ts* | sort Device | Get-Sensor -Tags wmiterm*

# Create the "Total Sessions" channels
$servers | New-SensorFactoryDefinition { "Total Sessions" } -Agg { "$acc+$expr" } 0 -Start 1
$servers | New-SensorFactoryDefinition { "TS$($_.Device -replace "(.+)(\d\d)",'$2') Total Sessions" } 0 -Start 2

# Create the "Active Sessions" channels
$servers | New-SensorFactoryDefinition { "Total Active Sessions" } -Agg { "$acc+$expr" } 1 -Start ($servers.Count + 2)
$servers | New-SensorFactoryDefinition { "TS$($_.Device -replace "(.+)(\d\d)",'$2') Active Sessions" } 1 -Start ($servers.Count + 3)
```
```
#1:Total Sessions
channel(1001,0)+channel(1002,0)+channel(1003,0)
#2:TS02 Total Sessions
channel(1001,0)
#3:TS01 Total Sessions
channel(1002,0)
#4:TS03 Total Sessions
channel(1003,0)
#5:Total Active Sessions
channel(1001,1)+channel(1002,1)+channel(1003,1)
#6:TS02 Total Sessions
channel(1001,1)
#7:TS01 Total Sessions
channel(1002,1)
#8:TS03 Total Sessions
channel(1003,1)
```

## Get Sensor Factory Sources

The sensors and channels that comprise a sensor factory can be retrieved using the `Get-SensorFactorySource` cmdlet.

```powershell
C:\> flt type eq "sensor factory" | Get-Sensor -Count 1 | Get-SensorFactorySource

Name               Id      Device      Group           Probe           Status
----               --      ------      -----           -----           ------
Memory             2010    dc-1        Servers         Local Probe     Up
Memory             2011    sql-1       Servers         Local Probe     Down
Memory             2012    exch-1      Servers         Remote Probe    DownAcknowledged
```

If a sensor that is not a sensor factory is passed to `Get-SensorFactorySource`, an exception will be thrown.

By default `Get-SensorFactorySource` will retrieve the sensors that comprise a sensor factory. To retrieve the source channels instead, the `-Channels` parameter can be specified

```powershell
C:\> flt type eq "sensor factory" | Get-Sensor -Count 1 | Get-SensorFactorySource -Channels

Name                SensorId    Id    LastValue LimitsEnabled UpperErrorLimit LowerErrorLimit ErrorLimitMessage
----                --------    --    --------- ------------- --------------- --------------- -----------------
Available Memory    2010         0    100 MByte          True              95                 PANIC!! PANIC!!!
Available Memory    2011         0    235 MByte         False
Available Memory    2012         0    312 MByte         False
```

## See Also

* [[Sensors]]
* [PRTG Manual](https://www.paessler.com/manuals/prtg/sensor_factory_sensor)