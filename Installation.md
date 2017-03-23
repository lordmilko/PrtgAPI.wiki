PrtgAPI can be installed in Visual Studio or PowerShell via the `Install-Package` cmdlet

```powershell
Install-Package PrtgAPI
```

When installing into PowerShell, if you have both the nuget.org and PowerShell Gallery package sources installed on your machine, you will need to specify the provider you wish to install from, e.g.

```powershell
Install-Package PrtgAPI -Provider PowerShellGet
```

To uninstall PrtgAPI, use the Uninstall-Package cmdlet

```powershell
Uninstall-Package PrtgAPI
```

When using PowerShell, you will not be able to uninstall the package if the module has been loaded into the current session. This can be resolved by opening a new instance of PowerShell.