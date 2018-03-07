### Contents
* [C#](#c)
* [PowerShell](#powershell)

## C#

PrtgAPI is capable of emitting verbose logging information via the `LogVerbose` event handler of a `PrtgClient`

```c#
client.LogVerbose (sender, args) => {
    Console.WriteLine(args.Message);
}
```

The most common type of logging used by PrtgAPI is emitting the HTTP URL that was constructed and how it is going to be executed (synchronously, asynchronously or via streaming). By copying and pasting this URL from the event handler directly into your web browser, it is possible to tweak and modify requests and see exactly what the output is. This can be quite useful when you're the lead developer on a C#/PowerShell module that basically revolves around executing web requests.

## PowerShell

PrtgAPI cmdlets are capable of emitting verbose logging information, including the HTTP URL they are executing, based on the value of the *Verbose Action Preference*, controlled via `$VerboseActionPreference` or by specifying `-Verbose` to the cmdlet you wish to analyze

```powershell
C:\> Get-Device -Verbose | Get-Sensor | Pause-Object -Forever -Verbose

VERBOSE: Get-Device: Synchronously executing request http://prtg.example.com/api/table.xml?content=devices...