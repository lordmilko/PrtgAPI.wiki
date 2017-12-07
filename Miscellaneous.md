### Contents
* [C#](#c)
    * [PRTG System Status](#prtg-system-status)
* [PowerShell](#powershell)
    * [Open PRTG Objects](#open-prtg-objects)
    * [PRTG System Status](#prtg-system-status-1)

## C#

### PRTG System Status

The current system of a PRTG Server, including license, configuration and version details can be retrieved using the `GetStatus` method.

```c#
var status = client.GetStatus();
```

## PowerShell

### Open PRTG Objects

PrtgAPI can open any Sensor, Device, Group or Probe in a web browser by piping the corresponding object to `Open-PrtgObject`

```powershell
Get-Sensor -Tags wmicpu* | Open-PrtgObject
```

`Open-PrtgObject` will open a new tab for each object in your systems default web browser. Care should be taken when opening too many tabs at once.

### PRTG System Status

The current system of a PRTG Server, including license, configuration and version details can be retrieved using the `Get-PrtgStatus` cmdlet.

```powershell
C:\> Get-PrtgStatus

DateTime        : 11/11/2017 10:36:11 PM
Version         : 17.4.33.3283
NewLogs         : 0
NewAlarms       : 2
LicenseType     : Commercial
IsCluster       : True
ClusterNodeType : Master
ClusterNodeName : PRTG Network Monitor (Master)
...
```