## C&#35;

PrtgAPI can be installed within Visual Studio via the NuGet Package Browser or the Package Manager Console

```powershell
Install-Package PrtgAPI
```

All interactions performed by PrtgAPI are accessed via the `PrtgClient` class. To create a `PrtgClient`, specify the server, username and password you wish to connect to PRTG with. All classes in PrtgAPI can be found under the `PrtgAPI` namespace.

```c#
var client = new PrtgClient("prtg.mycoolsite.com", "username", "password");
```

When called with a password, PrtgAPI will immediately attempt to resolve your _PassHash_ - an alternate authentication scheme used by PRTG. Once your PassHash has been retrieved, your password is discarded.

If you wish to use your PassHash instead of your password, you can instruct the `PrtgClient` constructor to treat the `pass` field as a PassHash by specifying the `AuthMode` parameter.

```c#
var client = new PrtgClient("prtg.example.com", "username", "123456", AuthMode.PassHash);
```

As the PRTG is stateless, there is no need to dispose of your client after you have finished using it.

To begin retrieving data from PRTG, please see [[Sensors]]

## PowerShell

PrtgAPI can be installed in PowerShell via the `Install-Package` or `Install-Module` cmdlet

```powershell
Install-Package PrtgAPI
```

If you have both the nuget.org and PowerShell Gallery package sources installed on your machine, you will need to specify the provider you wish to install from, e.g.

```powershell
Install-Package PrtgAPI -Provider PowerShellGet
```

To connect to a PRTG Server, call the `Connect-PrtgServer` cmdlet.

```powershell
Connect-PrtgServer prtg.mycoolsite.com (Get-Credential)
```

You will be prompted to enter your credentials. If you wish to use PrtgAPI in a script you can use the `New-Credential` cmdlet to create a `PSCredential` for you

```powershell
Connect-PrtgServer prtg.mycoolsite.com (New-Credential username password)
```

To view your current client, invoke the `Get-PrtgClient` cmdlet

```powershell
C:\> Get-PrtgClient

Server   : prtg.mycoolsite.com
Username : username
Passhash : 1234567890
```

To disconnect from a PRTG Server (clear your `PrtgClient`) call the `Disconnect-PrtgServer` cmdlet.

If you attempt to call `Connect-PrtgServer` when already connected to a PRTG Server, you will get an error. To override this behavior (and connect to a potentially different PRTG Server) invoke `Connect-PrtgServer` with the `-Force` parameter.

```powershell
Connect-PrtgServer prtg.mycoolestsite.com -Force
```

To begin retrieving data from PRTG, please see [[Sensors]]