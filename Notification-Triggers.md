### Contents
* [C#](#c)
    * [Get](#get)
    * [Add](#add)
    * [Modify](#modify)
    * [Remove](#remove)
* [PowerShell](#powershell)
    * [Get](#get-1)
    * [Add](#add-1)
    * [Modify](#modify-1)
    * [Remove](#remove-1)
* [Trigger Channels](#trigger-channels)

## C&#35;

PrtgAPI allows you to create and modify notification triggers that have been defined on Sensors, Devices, Groups and Probes. Triggers can be created completely from scratch, or can be derived from existing triggers (allowing you to easily clone triggers across your environment).

### Get

All notification triggers that are applied to an object (including any inherited from an objects parent) can be retrieved via the `GetNotificationTriggers` method.

```c#
//Get all notification triggers applied to the object with ID 1234
var triggers = client.GetNotificationTriggers(1234);
```

All notification trigger types (state, volume, threshold, etc) share a common `NotificationTrigger` type. `NotificationTrigger` objects can be further used as templates for creating new triggers and identifying a trigger to modify or remove. For more information, see Add, Modify and Remove sections below.

### Add

Brand new triggers can be defined on objects using the `AddNotificationTriggers` method. Due to the number of fields that can be defined on notification triggers across the variety of notification trigger types, in order to add (or modify) a notification trigger a `TriggerParameters` object must be defined.

PrtgAPI defines the following trigger parameter types for each type of notification trigger supported by PRTG

* StateTriggerParameters
* ChangeTriggerParameters
* SpeedTriggerParameters
* VolumeTriggerParameters
* ThresholdTriggerParameters

Each type defines several constructors for either adding or editing a notification trigger.

Triggers can be created from scratch
```c#
//Create a new state notification trigger and add it to the object with ID 1001
//StateTriggerParameters have default properties that mirror those in the PRTG UI:
//Trigger state is Down while Latency and EscalationLatency are 60 and 300 seconds
// respectively. All other properties are null or 0
var params = new StateTriggerParameters(1001)
{
    Latency = 40
};

client.AddNotificationTrigger(params);
```
Or can be based on an existing trigger
```c#
//Add a new threshold trigger using the settings of an existing trigger,
//setting the OnNotificationAction to be the "Ticket Notification" action

//Get the first threshold trigger defined on the object with ID 1001
var trigger = client.GetNotificationTriggers(1001).First(t => t.TriggerType == TriggerType.Threshold);

//Get the Ticket Notification NotificationAction
var action = client.GetNotificationActions().First(a => a.Name == "Ticket Notification");

//Create a new set of threshold trigger parameters for applying a threshold trigger on the
object with ID 2002 using the settings of an existing notification trigger
var params = new ThresholdTriggerParameters(2002, trigger)
{
    OnNotificationAction = action
};

//Add the trigger to the target object
client.AddNotificationTrigger(params);
```

Not all objects support all notification trigger types. When a new notification trigger is added, PrtgAPI will automatically perform a lookup against the target object to determine the notification trigger types that are supported. If the specified trigger type is not applicable, an `InvalidTriggerTypeException` will be thrown listing the types that are supported.

### Modify

### Remove

## PowerShell

## Trigger Channels

Certain trigger types (including Threshold, Speed and Volume triggers) support specifying specific channels that should be used to alert on. When a trigger is defined on a container object (Device, Group or Probe) PRTG supports specifying high level identifiers, including the following

* `Primary` (the sensor's primary channel)
* `Total` (the sensor's Total channel (if applicable))
* `TrafficIn` (the sensor's TrafficIn channel (if applicable))
* `TrafficOut` (the sensor's TrafficOut channel (if applicable))

When a notification trigger is applied directly to a sensor, PRTG requires that any channels specified refer to an actual channel defined on the object. PrtgAPI supports this functionality via the `TriggerChannel` type. The `TriggerChannel` type is like *enums on steroids*. In C#, `TriggerChannel` defines static members that correspond to each of the trigger channel types applicable to container objects

```c#
//C#
var params = new SpeedTriggerParameters(1001)
{
    Channel = TriggerChannel.Primary
};
```
```powershell
# PowerShell
$params = New-TriggerParameter 1001 Speed
$params.Channel = "Primary"
```
For notification triggers that must be applied directly to sensors, it is possible to utilize `Channel` objects via an implicit cast

```c#
//C#
var channel = client.GetChannel(1001, "Percent Available Memory").First();

var params = new SpeedTriggerParameters(1001)
{
    Channel = channel
};
```
```powershell
# PowerShell
$channel = Get-Sensor -Id 1001 | Get-Channel "Percent Available Memory"

$params = New-TriggerParameter 1001 Speed
$params.Channel = $channel
```

When a notification trigger containing a `TriggerChannel` is added or modified, PrtgAPI will automatically validate whether the specified channel is applicable to the target object. If the specified channel is not applicable, an `InvalidOperationException` will be thrown.

## See Also

* [[Channels]]
* [[Sensors]]
* [[Devices]]
* [[Groups]]
* [[Probes]]