PrtgAPI supports executing a number of administrative operations pertaining to the PRTG Core Server and its associated probes. The following methods and cmdlet correspond with the items found under *Setup -> System Administration -> Administrative Tools* in the PRTG UI.

### Contents
* [C#](#c)
    * [Restart Core Service](#restart-core-service)
    * [Restart Probe Service](#restart-probe-service)
* [PowerShell](#powershell)
    * [Restart Core Service](#restart-core-service-1)
    * [Restart Probe Service](#restart-probe-service-1)

## C&#35;

### Restart Core Service

PrtgAPI is capable of restarting the PRTG Core Service and PRTG Probe Services of any server connected to a PRTG installation.

The PRTG Core Service can be restarted with the `RestartCore` method.

```c#
// Restart the PRTG Core Service. WARNING: this will cause PRTG to
// become unavailable for a potentially length period of time
client.RestartCore();
```

Depending on the size of your PRTG install, it can take some time for the PRTG Core Service to both shut down as well as start back up and fully initialize. As such the `RestartCore` method should be used with caution. If PRTG is part of a cluster, this will only restart the server specified by the current `PrtgClient`.

### Restart Probe Service

The PRTG Probe Service can be restarted with the `RestartProbe` method. `RestartProbe` allows specifying the ID of the probe whose service should be restarted. If `null` is specified, the PRTG Probe Service will be restarted on all probes currently connected to PRTG.

```c#
// Restart the probe with ID 3005
client.RestartProbe(3005);
```
```c#
// Restart the probe service of all probes currently
// connected to PRTG
client.RestartProbe(null);
```

## PowerShell

### Restart Core Service

PrtgAPI is capable of restarting the PRTG Core Service and PRTG Probe Services of any server connected to a PRTG installation.

The PRTG Core Service can be restarted with the `Restart-PrtgCore` cmdlet.

```powershell
Restart-PrtgCore
```

When `Restart-PrtgCore` is executed, it will prompt you to confirm you wish to restart the PRTG Core Service. To override this prompt the `-Force` parameter can be specified.

```powershell
# WARNING: this will cease all monitoring and disconnect all users 
# from PRTG for a potentially lengthy period of time.
Restart-PrtgCore -Force
```

By default, `Restart-PrtgCore` will attempt to wait up to one hour for the PRTG Core Service to come back online before completing. If you do not wish the `Restart-PrtgCore` cmdlet to wait for the PRTG to reinitialize, `-Wait:$false` can be specified to override this behavior.

```powershell
# Restart the PRTG Core Service without waiting for it to come back online.
Restart-PrtgCore -Wait:$false
```

The timeout duration can also be adjusted by specifying a custom value to the `-Timeout` parameter (in seconds)

```powershell
# Restart the PRTG Core Service, giving it 10 minutes to
# restart before throwing an exception
Restart-PrtgCore -Timeout 600
```

If the PRTG Core Service does not restart within the specified timeout period, a `TimeoutException` will be thrown.

### Restart Probe Service

The PRTG Probe Service a specified probe can be restarted with the `Restart-Probe` cmdlet.

```powershell
# Restart the PRTG Probe Service of all probes whose name contains "contoso"
Get-Probe *contoso* | Restart-Probe
```

If no probe is specified, `Restart-Probe` will restart the PRTG Probe Service of all probes currently connected to your PRTG server.

```powershell
# Restart the PRTG Probe Service on all currently connected PRTG Probes
Restart-Probe
```

When `Restart-Probe` is executed, it will prompt you to confirm you wish to restart the PRTG Probe Service. To override this prompt the `-Force` parameter can be specified.

```powershell
# WARNING: this will cease on each probe as it is restarted without
# requiring any confirmation
Restart-Probe -Force
```

By default, `Restart-Probe` will attempt to wait up to one hour for all PRTG Probe Services to come back online before completing. If you do not wish the `Restart-Probe` cmdlet to wait for all services to restart and reconnect to PRTG, `-Wait:$false` can be specified to override this behavior.

```powershell
# Restart the probe with ID 2004 without waiting for it to restart
Get-Probe -Id 2004 | Restart-Probe -Wait:$false
```

The timeout duration can also be adjusted by specifying a custom value to the `-Timeout` parameter (in seconds)

```powershell
# Restart the PRTG Probe Service of the probe with ID 2004, giving
# it 10 minutes to restart before throwing an exception
Get-Probe -Id 2004 | Restart-Probe -Timeout 600
```