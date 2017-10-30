### Contents
* [C#](#c)
    * [Sensor Creation](#sensor-creation)
        * [Supported](#supported)
        * [Unsupported](#unsupported)
             * [Quick And Dirty](#quick-and-dirty)
             * [Well Typed](#well-typed)
    * [Cloning](#cloning)
    * [Auto-Discovery](#auto-discovery)
* [PowerShell](#powershell)
    * [Sensor Creation](#sensor-creation-1)
        * [Supported](#supported-1)
        * [Unsupported](#unsupported-1)
    * [Cloning](#cloning-1)
    * [Auto-Discovery](#auto-discovery-1)

## C&#35;

### Sensor Creation

***From PrtgAPI 0.7.2***

PrtgAPI is capable of creating brand new instances of all sensor types supported by PRTG. Due to the sheer number of available sensor types however, PrtgAPI only includes native support for a limited subset of this range. For all other sensor types, PrtgAPI defines an interface that allows custom sensor parameters to be created.

---

#### Supported

In order to add a sensor you must first create a `BaseSensorParameters` object of the sensor type you wish to add.

*Currently, PrtgAPI only natively supports creating EXE/Script Advanced sensors*

```c#
//Create a set of sensor parameters for creating an EXE/Script Advanced sensor
var parameters = new ExeXmlSensorParameters("testScript.ps1");
```

All properties of a sensor parameters can object can be specified in the object's constructor. Any values that are not specified will be instantiated with their default values (shown via IntelliSense).

In order to add a sensor, call the `AddSensor` method with the ID of the device the sensor will apply to, as well as the parameters that define the sensor to create.

```c#
// Create an EXE/Script Advanced sensor named "Super Important Script!"
// that executes "super important.ps1" with arguments "dc-1 2000",
// a mutex of "superimportant1", a timeout of 70 seconds and executes once every 5 minutes

//You can specify values either in the constructor, or via object initialization
var parameters = new ExeXmlSensorParameters("super important.ps1", "Super Important Script!")
{
    ExeParameters = "dc-1 2000",
    Mutex = "superimportant1",
    Timeout = 70,
    Interval = ScanningInterval.FiveMinutes
};

//Add the sensor to the device with ID 2001
client.AddSensor(2001, parameters);
```

Parameters that are required by a sensor (such as the ExeName of an EXE/Script Advanced sensor) are validated by `AddSensor` when the sensor is added. If a required field is missing a value, PrtgAPI will throw an `InvalidOperationException` specifying the property that was missing a value.

---

#### Unsupported

Parameters that are not yet supported by PrtgAPI can still be added to PRTG via the `RawSensorParameters` type. `RawSensorParameters` provides a large level of versatility, ranging from flinging together a collection of parameters for creating a sensor in a fairly specific way to defining whole new sensor parameter types specific to your desired sensor.

When defining sensor parameters for a new sensor type, the first thing you must know is the parameters required to create the sensor. This can be determined by tracing your computer with [Fiddler](https://www.telerik.com/fiddler), adding the specified sensor via the PRTG UI and inspecting the parameters under *TextView* of the URL `addsensors5.htm`. For example, when an EXE/Script Advanced sensor is added, the sensor parameters are as follows:

```
name_=XML+Custom+EXE%2FScript+Sensor&parenttags_=C_OS_VMware+parenttag&tags_=xmlexesensor&
priority_=3&exefile_=test.ps1%7Ctest.ps1%7C%7C&exefilelabel=&exeparams_=&environment_=0&
usewindowsauthentication_=0&mutexname_=&timeout_=60&writeresult_=0&intervalgroup=0&
intervalgroup=1&interval_=60%7C60+seconds&errorintervalsdown_=1&inherittriggers=1&
id=2136&sensortype=exexml
```

Spaces are encoded as plus signs (+), whereas other symbols are encoded as `%__`. Before beginning, it is recommended to split up and [decode your parameters](https://www.w3schools.com/tags/ref_urlencode.asp) to see what symbols are used in your parameters in case any fields require their values to be written in a certain way. After completing these steps, it can be seen EXE/Script Advanced sensors contain the following parameters

| Name                      | Value                        | Description                          |
| ------------------------- | ---------------------------- | ------------------------------------ |
| name_                     | XML Custom EXE/Script Sensor | Sensor Name                          |
| parenttags_               | C_OS_VMware parenttag        | Parent Tags                          |
| tags_                     | xmlexesensor                 | Tags                                 |
| priority_                 | 3                            | Priority                             |
| exefile_                  | test.ps1\|test.ps1\|\|       | EXE/Script                           |
| exefilelabel_             |                              | N/A                                  |
| exeparams_                |                              | Parameters                           |
| environment_              |                              | Environment                          |
| usewindowsauthentication_ | 0                            | Security Context                     |
| mutexname_                |                              | Mutex Name                           |
| timeout_                  | 60                           | Timeout                              |
| writeresult_              | 0                            | EXE Result                           |
| intervalgroup             | 0                            | Inherit Interval                     |
| intervalgroup             | 1                            | Inherit Interval                     |
| interval_                 | 60\|60 seconds               | Scanning Interval                    |
| errorintervalsdown_       | 1                            | If a Sensor Query Fails              |
| inherittriggers           | 1                            | Inherit Triggers (Notifications Tab) |
| id                        | 2136                         | Device ID                            |
| sensortype                | exexml                       | Sensor Type                          |

Not all parameters necessarily need to be included in your sensor parameters. `id` never needs to be defined, as this is determined via the `deviceId` passed to the `AddSensor` method. Other parameters such as `name_` and `inherittriggers` are also unnecessary, being defined under the `BaseSensorParameters` type. You may also find that certain parameters are also unnecessary (`parenttags_`) or even redundant (multiple `intervalgroup` instances). Based on how sophisticated you wish to make your custom parameter wrappers, it is up to you to determine that specifying the value of a parameter actually has the desired effect.

#### Quick And Dirty

The easiest way to create an unsupported sensor is to instantiate a new `RawSensorParamaters` object, adding the required parameters to the underlying `Parameters` property

```c#
var parameters = new RawSensorParameters("raw c# sensor", "exexml")
parameters.Parameters.AddRange(new List<CustomParameter>
{
    new CustomParameter("tags_", "xmlexesensor"),
    new CustomParameter("priority_", "4"),
    new CustomParameter("exefile_", "test.ps1|test.ps1||"),
    new CustomParameter("exeparams_", "arg1 arg2 arg3"),
    new CustomParameter("environment_", 1),
    new CustomParameter("usewindowsauthentication_", 1),
    new CustomParameter("mutexname_", "testMutex"),
    new CustomParameter("timeout_", 70),
    new CustomParameter("writeresult_", 1),
    new CustomParameter("intervalgroup", 0),
    new CustomParameter("interval_", "30|30 seconds"),
    new CustomParameter("errorintervalsdown_", 2),
});

client.AddSensor(Settings.Device, parameters);
```

Appending to the underlying `Parameters` property is recommended over completely overwriting it, as overwriting will destroy any parameters that were assigned in the `RawSensorParameters` constructor, requiring these values to be included in the new list of parameters.

Based on your requirements, you can wrap the creation of the custom parameters up in a method accepting a variety of arguments you can plug into place or even derive a new sensor parameters type that performs all this work in the constructor. If you want to get really crazy however you can add some type safety to your parameter set.

#### Well Typed

If you are serious about adding new sensors in a production grade system and believe your custom parameters will be used a lot, in addition to housing your parameters in a type deriving from `RawSensorParameters`, it is recommended to encapsulate the underlying parameter set via a collection of properties that automatically serialize and deserialize values based on the expected type you would normally use the property with.

PrtgAPI defines the following methods for safely storing and retrieving values from the underlying parameter set

* `GetCustomParameter` / `SetCustomParameter`
* `GetCustomParameterInternal` / `SetCustomParameterInternal`
* `GetCustomParameterEnumXml` / `SetCustomParameterEnumXml`
* `GetCustomParameterBool` / `SetCustomParameterBool`
* `GetCustomParameterArray` / `SetCustomParameterArray`

Each method typically contains two overloads, allowing the parameter name to be specified via an `ObjectProperty` known to PrtgAPI, or via the raw parameter name (where the property is currently unsupported).

The following example shows a custom parameter type for adding EXE/Script Advanced sensors, demonstrating how `string`, `bool`, `enum` and `array` types can be safely stored and retrieved from the underlying parameter set. A secondary custom class is also defined to encapsulate the logic needed to serialize the `exefile_` parameter value into the form expected by PRTG. The `ExeName` property is also marked with the `RequireValue` attribute, which will cause the `AddSensor` method to throw an exception if it determines the specified property has either been assigned `null` or `string.Empty`.

```c#
public class ExeXmlRawSensorParameters : RawSensorParameters
{
    public ExeXmlRawSensorParameters(string sensorName, string sensorType, string exeName) : base(sensorName, sensorType)
    {
        ExeName = exeName;

        Tags = new[] {"xmlexesensor"};
        Priority = Priority.Three;
        InheritInterval = false;

        //Assign the other properties...
    }

    public string[] Tags
    {
        get { return GetCustomParameterArray("tags_", ' '); }
        set { SetCustomParameterArray("tags_", value, ' '); }
    }

    public Priority Priority
    {
        get { return (Priority)GetCustomParameterEnumXml<Priority>("priority_"); }
        set { SetCustomParameterEnumXml("priority_", value); }
    }

    [RequireValue(true)]
    public string ExeName
    {
        get { return ((ScriptName)GetCustomParameterInternal("exefile_")).Name; }
        set { SetCustomParameterInternal("exefile_", new ScriptName(value)); }
    }

    public bool? InheritInterval
    {
        get { return GetCustomParameterBool("intervalgroup"); }
        set { SetCustomParameterBool("intervalgroup", value); }
    }

    //Define the other properties...
}

internal class ScriptName
{
    public string Name { get; set; }

    internal ScriptName(string name)
    {
        Name = name;
    }

    public override string ToString()
    {
        return $"{Name}|{Name}||";
    }
}
```

For complete examples on defining sensor parameter types, see [ExeXmlSensorParameters](https://github.com/lordmilko/PrtgAPI/tree/master/PrtgAPI/Parameters/ObjectManipulation/Sensors/ExeXmlSensorParameters.cs) and [ExeXmlRawSensorParameters](https://github.com/lordmilko/PrtgAPI/tree/master/PrtgAPI.Tests.IntegrationTests/ActionTests/Types/ExeXmlRawSensorParameters.cs).

### Cloning

Sensors, Devices and Groups are capable of being cloned with PrtgAPI via the `CloneObject` method.

```c#
//Clone the device named "dc-1" to a new device called "dc-2" specifying the
//IP Address/HostName of the new server to be 192.168.0.2 and storing the new
//device under the same group or probe as the original

var device = client.GetDevices(Property.Name, "dc-1").First();

var newDeviceId = client.CloneObject(device.Id, "dc-2", "192.168.0.2", device.ParentId);
```
```c#
//Clone the sensor with ID 1001 under its parent device, naming the new sensor
//"Clone of <original name>"
var sensor = client.GetSensors(Property.Id, 1001).First();

var newSensorId = client.CloneObject(sensor.Id, $"Clone of {sensor}", sensor.ParentId);
```

When an object is cloned PRTG will return the object ID of the resultant object. As cloned objects are paused by default, you will likely want to execute a *Resume* request via the `ResumeObject` method

```c#
client.ResumeObject(newSensorId);
```

Note however that depending on the speed of your PRTG install, PRTG may take some time to actually finalize creating the object. If an object is still in the process of being created, any attempts to retrieve the new object will return nothing. This can be remediated by executing repeated requests until the object can be resolved

```c#
//Try real hard to resolve the desired object

List<Sensor> sensors;
var delay = 3;

//Loop until the object is resolved. In a real program you may wish to limit the total
//number of retries
do
{
    sensors = client.GetSensors(Property.Id, newSensorId);

    //If the object hasn't been created yet, we'll sleep for a few seconds to give the
    //object more time to create. With each successive fail we wait twice as long as
    //before
    if(sensors.Count == 0)
    {
        Thread.Sleep(delay * 1000);
        delay *= 2;
    }
} while(sensors.Count == 0);

client.ResumeObject(sensors.First().Id);
```

### Auto-Discovery

If an auto-discovery has not been run on a device yet, or you wish to re-run an auto-discovery you can do so using the `AutoDiscover` method.

```c#
//Initiate an auto-discovery on the device with ID 1001
client.AutoDiscover(1001);
```

Depending on the size of your PRTG installation, auto-discovery operations can cause significant issues on your core server. As such care should be taken when programmatically initiating multiple auto-discovery operations. PRTG will only execute a maximum of 10 auto-discovery operations at once. If more than 10 auto-discovery operations are requested, PRTG will queue all operations and initiate them as slots become available.

## PowerShell

### Sensor Creation

***From PrtgAPI 0.7.2***

#### Supported

#### Unsupported

### Cloning

Sensors, Devices and Groups can be cloned with PrtgAPI via the `Clone-Sensor`, `Clone-Device` and `Clone-Group` cmdlets respectively.

```powershell
# Clone a ping sensor into the device with ID 1001
$newSensor = Get-Sensor ping -count 1 | Clone-Sensor 1001
```

When cloning sensors and groups, typically you want the new object to be the same as the old (just present under a new parent). As such, if a custom name is not specified PrtgAPI will automatically use the name of the input object. When cloning devices however you typically wish to modify the device to point to a new system; as such, if a custom device name is not specified PrtgAPI will automatically name the new object *Clone of &lt;device name&gt;*

```powershell
# Clone all WMI CPU Load sensors to under the device with ID 1001, naming each
# sensor "CPU"
$newSensors = Get-Sensor -Tags wmicpu* | Clone-Sensor 1001 "CPU"
```
```powershell
# Clone all WMI CPU Load sensors to under the device with ID 1001, naming each
# sensor "CPU (<deviceName>)"
$newSensors = Get-Sensors -Tags wmicpu* | foreach {
    Clone-Sensor 1001 "CPU ($($_.Device))"
}
```
```powershell
# Clone the device with ID 1000 into the group or probe with ID 2001 naming the
# device "dc-2"
# and settings its hostname to "dc-2.contoso.local"
$newDevice = Get-Device -Id 1000 | Clone-Device 2001 "dc-2" "dc-2.contoso.local"
```
If a hostname is not specified for a device, PrtgAPI will automatically use the `Host` property of the input object.

When an object has been cloned, by default it will be paused, requiring the object be unpaused either via the PRTG UI or via a call to `Resume-Object`. As such, all `Clone-*` cmdlets will automatically attempt to resolve the object ID of the object created by PRTG into its resultant object that would typically be returned from either `Get-Sensor`, `Get-Device` or `Get-Probe` to use in further processing.

Depending on the speed of your PRTG install, it may take several seconds for the object to be fully created. In the event the object is not created by the time PrtgAPI asks for it, PrtgAPI will send a message to the PowerShell Warning Stream indicating the request failed, as well as the number of further attempts it will make to resolve the object (up to a maximum of 4). PrtgAPI will double the time it waits between each successive retry to give PRTG a chance to fully complete the object. Resolving an object can be cancelled at any time by pressing `Ctrl+C` on your keyboard.

If you wish to disable object resolution, you can specify `-Resolve:$false`. This will cause PrtgAPI to provide a general overview of the cloned object using the information already available to it.

```powershell
C:\> Get-Sensor -Id 1001 | Clone-Sensor 2001 "New Sensor" -Resolve:$false

Id    Name
--    ----
3001  New Sensor
```

### Auto-Discovery

Auto-discovery operations can be batch initiated on devices using the `Start-AutoDiscovery` cmdlet.

```powershell
# Start an auto-discovery operation on every device in your PRTG Server (don't do this)
Get-Device | Start-AutoDiscovery
```

Depending on the size of your PRTG installation, auto-discovery operations can cause significant issues on your core server. As such care should be taken when programmatically initiating multiple auto-discovery operations. PRTG will only execute a maximum of 10 auto-discovery operations at once. If more than 10 auto-discovery operations are requested, PRTG will queue all operations and initiate them as slots become available.

## See Also

* [[Sensors]]
* [[Devices]]
* [[Groups]]
* [ScanningInterval Type](https://github.com/lordmilko/PrtgAPI/wiki/Property-Manipulation#wrapper-types)