Contents
* [C#](#c)
    * [Get](#get)
    * [Add](#add)
    * [Remove](#remove)
* [PowerShell](#powershell)
    * [Get](#get-1)
    * [Add](#add-1)
    * [Modify](#modify-1)
    * [Remove](#remove-1)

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

### Modify

## PowerShell