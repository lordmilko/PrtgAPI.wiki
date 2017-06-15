To facilitate connecting to and switching between PRTG Servers within PowerShell, PrtgAPI can store your connection details in your PowerShell profile and use them to automatically connect to your PRTG Server.

PrtgAPI stores your server address and username in plain text, however encrypts your passhash `SecureString`, preventing the value from being decrypted outside of the user account and computer under which it was created.

It is not recommended to store credentials anywhere other than your work PC. For scripting purposes it is recommended to use `Get-Credential` or `New-Credential` to retrieve your login details.

Note: if you are using Active Directory authentication with PRTG, if you ever change your password this may cause your PRTG Passhash to change as well. If you wish to update your stored credentials you will need to uninstall then reinstall the relevant server (see below)

## Installation

To register a connection in your PowerShell profile, once connected to your server run `Install-GoPrtgServer`

```powershell
Install-GoPrtgServer
```

If you have multiple PRTG Servers you may wish to switch between, you can define an optional alias to refer to your connection

```powershell
Install-GoPrtgServer dev
```

## Connection

To connect to your server, run `Connect-GoPrtgServer` (alias: `GoPrtg`)

```powershell
GoPrtg
```

If you do not specify an argument to `GoPrtg`, `GoPrtg` will automatically connect to the first server listed in your profile. To connect to a specific server, specify a server name, alias or wildcard that matches part of the server name.

```powershell
GoPrtg dev
```
```powershell
GoPrtg prtgdev*
```
```powershell
GoPrtg prtgdev.example.com
```

## Modification

To update the alias of a GoPrtg server, first connect to the server then run `Set-GoPrtgAlias`, specifying the new alias you wish to set for the connection.

```powershell
Set-GoPrtgAlias work
```

## Uninstallation

To uninstall a GoPrtg server, run

```powershell
Uninstall-GoPrtgServer
```

If you have more than one server registered, you will need to specify a server name, alias or wildcard matching one or more server names. When the last server is removed from your profile. To remove all GoPrtg functions at once, you can run `Uninstall-GoPrtgServer` specifying the `-Force` parameter

```powershell
Uninstall-GoPrtgServer dev
```
```powershell
Uninstall-GoPrtgServer -Force
```

## Enumeration

To view a list of GoPrtg servers registered in your profile, run

```powershell
Get-GoPrtgServer
```

To view a specific subset of servers, you may also optionally specify a server name, alias or wildcard matching a server name

```powershell
Get-GoPrtgServer *example.com
```