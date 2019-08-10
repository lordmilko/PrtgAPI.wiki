## Compilation

***Some of this information applies to an unreleased version of PrtgAPI***

PrtgAPI provides full support for .NET Core, providing target frameworks for both `net452` and `netstandard2.0`

Due to the current poor state of .NET Core tooling however, for *development* PrtgAPI provides both .NET Core SDK style projects (compatible with `dotnet.exe` / Visual Studio 2017+) as well as legacy .NET Framework style projects (compatible with Visual Studio 2015+). The *PrtgAPI Build Environment* provides a unified interface for compiling both the SDK and legacy style solutions.

--

PrtgAPI requires Visual Studio 2015. To compile PrtgAPI, simply open the file `PrtgAPI.sln` in the root of the repository then select Build -> Build Solution within Visual Studio.

PrtgAPI depends on several NuGet packages in order to compile. If you have disabled automatic restoration of NuGet packages, you can manually restore packages by right clicking the PrtgAPI solution within Solution Explorer and selecting *Restore NuGet Packages*

## Tests

If you wish to run any unit tests, ensure Test -> Test Settings -> Keep Test Execution Engine Running is unticked to prevent the PowerShell tests from locking the assemblies (preventing recompilation or moving the files somewhere else). It is advised to group the tests in Test Explorer by Project to separate unit tests from integration tests.

If you wish to run integration tests, it is recommended to create a separate server for integration testing. When integration tests are run, PrtgAPI will create a backup of your PRTG configuration, run its tests, and then revert the server to its original settings. If integration tests do not run to their completion, PrtgAPI will automatically restore the previous config upon next executing integration tests.

To configure PrtgAPI for integration testing, please specify values for all fields listed in `PrtgAPI.Tests.IntegrationTests\Settings.cs` with values specific to your server. The system running integration tests must be able to connect directly to the server over the network. When specifying the credentials to connect to your server, you must specify a local user on the server; domain users are not currently supported.