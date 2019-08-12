### Contents
* **Overview**
* [[Dependencies]]
* [[Compilation]]
* [[Testing]]
* [[Version]]
* [[CI]]

## Overview

PrtgAPI is now a cross platform project, compatible with Windows, macOS and Linux. As such, it is important that users on either of these platforms are able to compile PrtgAPI with ease. From a development perspective, it is also important that various aspects of the PrtgAPI project (such as unit tests, simulating CI, etc) can be easily tested on a variety of systems.

The PrtgAPI Build Environment provides a cross platform *shell* capable of managing *all aspects of the PrtgAPI project development lifecycle*. A wide array of commands are available, all discoverable via the `Get-PrtgCommand` cmdlet:

Name                   | Category | Description                                                                |
---------------------- | -------- | -------------------------------------------------------------------------- |
Clear-PrtgBuild        | Build    | Clears the output of one or more previous PrtgAPI builds                   |
Invoke-PrtgBuild       | Build    | Compiles PrtgAPI from source                                               |
Get-PrtgCoverage       | CI       | Generates a code coverage report for PrtgAPI                               |
New-PrtgPackage        | CI       | Creates NuGet packages from PrtgAPI for distribution                       |
Simulate-PrtgCI        | CI       | Simulates building PrtgAPI under a Continuous Integration environment      |
Get-PrtgCommand        | Help     | Retrieves commands that are available in the PrtgAPI Build Environment     |
Get-PrtgHelp           | Help     | Opens the PrtgAPI Wiki for getting help compiling PrtgAPI                  |
Get-PrtgTestResult     | Test     | Retrieve test results from the last invocation of Invoke-PrtgTest          |
Invoke-PrtgTest        | Test     | Executes tests on a PrtgAPI build                                          |
Get-PrtgLog            | Utility  | Continuously retrieves logs emitted by the PrtgAPI Build Environment       |
Install-PrtgDependency | Utility  | Installs dependencies required to use the PrtgAPI Build Environment        |
Invoke-PrtgAnalyzer    | Utility  | Analyzes best practice rules on PrtgAPI PowerShell files                   |
Start-PrtgAPI          | Utility  | Starts a new PowerShell console containing the compiled version of PrtgAPI |
Get-PrtgVersion        | Version  | Retrieves version information used by various components of PrtgAPI        |
Set-PrtgVersion        | Version  | Sets the version of all components used when building PrtgAPI              |
Update-PrtgVersion     | Version  | Increments the version of all components used when building PrtgAPI        |

## Dependencies

The PrtgAPI Build Environment requires a number of dependencies in order to perform its functions. When a PrtgAPI Build Environment command is invoke, any missing commands/utilities will automatically be installed as required. The following table outlines the dependencies required by the build environment. Each dependency can also be manually installed by running `Install-PrtgDependency <name>`

| Name             | Category | Description                                                      |
| ---------------- | -------- | ---------------------------------------------------------------- |
| Chocolatey       | Build    | Package manager used for installing other dependencies           |
| dotnet           | Build    | .NET Core SDK. If `dotnet` is not available on the `PATH`, a copy will automatically be downloaded to `packages/dotnet-sdk` |
| codecov          | CI       | Used for uploading coverage reports to codecov                   |
| opencover        | CI       | Used for calculating code coverage                               |
| reportgenerator  | CI       | Used for generating coverage reports from opencover output files |
| vswhere          | Build    |Locates Visual Studio tools such as MSBuild and vstest.console    |
| NuGet            | Build    | Used for restoring and generating legacy project packages        |
| NuGetProvider    | CI       | Used for generating PowerShell packages                          |
| PowerShellGet    | CI       | Used for generating PowerShell packages                          |
| Pester           | Test     | Used for executing unit tests                                    |
| PSScriptAnalyzer | Utility  | Used for identifying PowerShell code defects                     |
| net452           | Build    | .NET Framework 4.5.2 reference assemblies required for compiling anything that targets .NET Framework 4.5.2 |
| net461           | Build    | .NET Framework 4.6.1 reference assemblies required for compiling anything that targets .NET Framework 4.6.1 / .NET Standard 2.0 |
