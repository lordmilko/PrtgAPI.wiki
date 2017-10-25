### Contents
* [C#](#c)
    * [Cloning](#cloning)
    * [Auto-Discovery](#auto-discovery)
* [PowerShell](#powershell)
    * [Cloning](#cloning-1)
    * [Auto-Discovery](#auto-discovery-1)

## C&#35;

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