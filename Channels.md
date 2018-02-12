### Contents
* [C#](#c)
* [PowerShell](#powershell)

## C&#35;

Channels can be retrieved for a specific sensor via the `GetChannels` method.

```c#
//Retrieve channels for the sensor with ID 1234
var channels = client.GetChannels(1234);
```
```c#
//Retrieve the channel for the sensor with ID that matches the specified name
var channel = client.GetChannels(1234, "Total").First();
```

That's all there is to it!

For information on modifying the properties of a channel, please see [[Property Manipulation]]

## PowerShell

Channels for one or more sensors can be retrieved via the `Get-Channel` cmdlet.

```powershell
C:\> Get-Sensor | Select -First 1 | Get-Channel

Name                SensorId    Id    LastValue LimitsEnabled UpperErrorLimit LowerErrorLimit ErrorLimitMessage
----                --------    --    --------- ------------- --------------- --------------- -----------------
Total               3001         0       0.32 %          True              95                 PANIC!! PANIC!!!
Processor 1         3001         1         <1 %         False
```

Channels can be filtered from output by specifying a name filter.

```powershell
C:\> Get-Sensor | Get-Channel *total*
```

By default `Get-Channel` displays a limited subset of properties. To view all properties returned from the respect, pipe the request to `Select-Object`, `Format-List` or `Format-Table` (optionally specifying a search filter)

```powershell
C:\> Get-Sensor -Count 1 | Get-Channel | fl *limit*

LimitsEnabled       : True
UpperErrorLimit     :
UpperWarningLimit   :
LowerErrorLimit     : 20
LowerWarningLimit   : 30
ErrorLimitMessage   : PANIC!!
WarningLimitMessage : PANIC!
```

`Channel` objects returned by `Get-Channel` only contain the ID of the sensor they belong to. If you wish to include the sensor name in your query, this can easily be achieved via the `Add-Member` cmdlet

```powershell
Get-Sensor | foreach { $_ | Get-Channel | Add-Member NoteProperty SensorName $_.Name -PassThru }
```

## See Also

* [[Property Manipulation]]