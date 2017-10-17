## PowerShell

PrtgAPI can open any Sensor, Device, Group or Probe in a web browser by piping the corresponding object to `Open-PrtgObject`

```powershell
Get-Sensor -Tags wmicpu* | Open-PrtgObject
```

`Open-PrtgObject` will open a new tab for each object in your systems default web browser. Care should be taken when opening too many tabs at once.