PrtgAPI enables retrieving and modifying the properties and settings of sensors, devices, groups, probes and channels in a reliable, type safe manner. PrtgAPI is capable of retrieving all properties of an object and displaying them all at once. For properties not currently supported by PrtgAPI, these properties can still be interacted with via their raw property names.

## C&#35;

### Retrieving Properties

Sensor, Device, Group and Probe properties can be retrieved from PRTG using each of their respective `Get<object>Properties` methods

```c#
//Retrieve all sensor properties
var sensorSettings = client.GetSensorProperties();
```
```c#
//Retrieve all device properties
var deviceProperties = client.GetDeviceProperties();
```

Channel objects do not have a separate method for retrieving their properties, as these details are included in the standard channel response. For more information on retrieving channels, please see [[Channels]].

To view a list of all properties currently supported by PrtgAPI, please install the PowerShell version of PrtgAPI and run one of the following commands

* Get-Help about_ObjectSettings
* Get-Help about_SensorSettings
* Get-Help about_ChannelSettings

### Modifying Properties

Properties for all supported object types can be modified using the `SetObjectProperty` method.

```c#
//Change the Windows Domain of the device with ID 1001 to "contoso"
client.SetObjectProperty(1001, ObjectProperty.WindowsDomain, "contoso");
```
```c#
//Change the UpperErrorLimit of the channel with ID 2 on the sensor with ID 1002 to 100
client.SetObjectProperty(1002, 2, ChannelProperty.UpperErrorLimit, 100);
```
When modifying a property with `SetObjectProperty`, PrtgAPI performs a type lookup of the specified property and verifies that the specified value is convertable to the target type. Type information is derived from the corresponding property returned from one of the `Get<object>Properties` methods (or in the case of Channels, the type of the property found on the `Channel` object).

PrtgAPI understands any dependent properties a property may have, and updates the values of these properties as well to make sure the target property takes effect. As the `WindowsDomain` property of an object is not active unless the `InheritWindowsCredentials` property is false, PrtgAPI will update the value of this property as well. This extends to multi-level relationships

```c#
//Set the database port under the "Credentials for Database Management Systems" section to 8080
//DBPortMode will also be set to Manual, and InheritDBCredentials will also be set to False
client.SetObjectProperty(1001, ObjectProperty.DBPort, 8080);
```
### Wrapper Types

Certain properties, such as Scanning Interval, support a range of valid values that can also be customized by the administrator. PrtgAPI defines custom types for representing these values, allowing static values to be accessed via predefined constants, or dynamic values to be used via a cast.

```c#
client.SetObjectProperty(1234, ObjectProperty.Interval, ScanningInterval.ThirtySeconds);
```
```c#
client.SetObjectProperty(1234, ObjectProperty.Interval, (ScanningInterval) new TimeSpan(0, 0, 30));
```

Note: if a custom scanning interval is specified that is not supported by PRTG, PRTG will automatically select the closest interval to the specified value.

### Unsupported Properties

Properties not yet supported by PrtgAPI can still be interacted with via the `GetObjectPropertyRaw` and `SetObjectPropertyRaw` methods respectively.

In order to interact with a raw property, you must first identify the raw name of the property used by PRTG. This can typically be done by inspecting the "name" attribute of the properties `<input>` tag on the Settings page of PRTG.

```html
<input class="text valid" data-rule-required="true" type="text" name="name_" id="name_" value="dc-1">
```
```c#
var name = client.GetObjectPropertyRaw(1001, "name_");
```
```c#
client.SetObjectPropertyRaw(1001, "name_", "New Name!");
```

Note: unsupported channel properties cannot be interacted with.

## PowerShell