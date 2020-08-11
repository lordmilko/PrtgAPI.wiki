### Contents
* [Common Errors](#common-errors)
* [C# Logging](#c-logging)
* [PowerShell Logging](#powershell-logging)
* [Debugging](#debugging)

## Common Errors

### Command was found in the module 'PrtgAPI', but the module could not be loaded

Your execution policy is likely set to `Restricted`, which prevents the execution of all scripts, including those downloaded from the PSGallery. To execute scripts on your local machine you must relax your execution policy to either `RemoteSigned` or `Unrestricted`

```powershell
Set-ExecutionPolicy RemoteSigned
```

The exact reason the PrtgAPI module cannot be loaded can be confirmed by running the command `Import-Module PrtgAPI`

### Server rejected connection on port 443

Your server does not support HTTPS. Manually specify `http://` instead

### The underlying connection was closed: Could not establish trust relationship for the SSL/TLS secure channel

Your server's SSL certificate is invalid, or you are attempting to connect to an SSL-enabled server via an IP Address. If your server has not properly been configured to use HTTPS, you must configure it to use HTTP instead. This can be done in the PRTG UI under *Setup -> System Administration -> User Interface -> Web Server: TCP Port for Web Server*

Alternatively, you can specify that PrtgAPI should ignore SSL errors when communicating with your PRTG server. When using PrtgAPI under the .NET Framework or Windows PowerShell this will affect all requests to your server for the life of your process. In .NET Standard and PowerShell Core this is merely limited to the life of your client.

```c#
//C#
var client = new PrtgClient("prtg.example.com", "username", "password", ignoreSSL: true);
```
```powershell
# PowerShell

# Specify to ignore SSL errors upon establishing a connection
C:\> Connect-PrtgServer prtg.example.com -IgnoreSSL

# Update an existing PRTG connection
C:\> goprtg
C:\> Set-PrtgClient -IgnoreSSL
```

### The underlying connection was closed: An unexpected error occurred on send

Your PRTG server has been locked down to only support TLS 1.2, however you are running on a version of .NET Framework that doesn't support TLS 1.2 by default. (Note that from PrtgAPI 0.9.12, due to changes in PRTG 20.1.55 TLS 1.2 support is now automatically enabled for you).

To communicate with servers running TLS 1.2, you must manually instruct .NET to use this protocol

```c#
//C#
ServicePointManager.SecurityProtocol = ServicePointManager.SecurityProtocol | SecurityProtocolType.Tls12
```

```powershell
# PowerShell
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
```

## C# Logging

PrtgAPI is capable of emitting verbose logging information via the `LogVerbose` event handler of a `PrtgClient`

```c#
client.LogVerbose (sender, args) => {
    Console.WriteLine(args.Message);
}
```

The most common type of logging used by PrtgAPI is emitting the HTTP URL that was constructed and how it is going to be executed (synchronously, asynchronously or via streaming). By copying and pasting this URL from the event handler directly into your web browser, it is possible to tweak and modify requests and see exactly what the output is. This can be quite useful when you're the lead developer on a C#/PowerShell module that basically revolves around executing web requests.

The types of events logged by PrtgAPI can be controlled via the `LogLevel` property of the `PrtgClient`. By default, only `Request` and `Trace` messages are logged.

```c#
//Log only request/response messages
client.LogLevel = LogLevel.Request | LogLevel.Response
```

## PowerShell Logging

PrtgAPI cmdlets are capable of emitting verbose logging information, including the HTTP URL they are executing, based on the value of the *Verbose Action Preference*, controlled via `$VerboseActionPreference` or by specifying `-Verbose` to the cmdlet you wish to analyze

```powershell
C:\> Get-Device -Verbose | Get-Sensor | Pause-Object -Forever -Verbose

VERBOSE: Get-Device: Synchronously executing request http://prtg.example.com/api/table.xml?content=devices...
```

By default, only `Request` and `Trace` messages are logged. This can be modified by specifying a `-LogLevel` to `Connect-PrtgServer` or calling `Set-PrtgClient` after a session has been established

```powershell
Set-PrtgClient -LogLevel All
```

## Debugging

When developing applications utilizing PrtgAPI with Visual Studio, if something doesn't seem right or you're generally curious as to how something works, you can step into the PrtgAPI source code by utilizing SourceLink. SourceLink requires Visual Studio 2017+

To configure SourceLink on a stock install of Visual Studio
1. Navigate to *Tools -> Options -> Debugging -> General* and make sure *Enable Just My Code* is disabled
2. Navigate to *Tools -> Options -> Debugging -> Symbols* and make sure you have the NuGet Symbol Server. If not, simply add the server `https://symbols.nuget.org/download/symbols` and make sure it is enabled

Upon stepping into a PrtgAPI method, you should get a prompt asking you whether you'd like to download sources from GitHub. Select yes, don't ask again.