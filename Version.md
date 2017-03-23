To prevent discrepancies between development and published versions, PrtgAPI controls the version of builds via the source files uploaded to the repository.

When PrtgAPI is built in the **Release** configuration, T4 Templates are used to update the following files
* **AssemblyFileVersion.cs**
* **AssemblyVersion.cs**
* **PrtgAPI.psd1**

## AssemblyFileVersion.cs

*AssemblyFileVersion.cs* is used to control the version of PrtgAPI.dll that is visible within Windows Explorer. *AssemblyFileVersion.cs* uses all four digits of the C# version definition.

## AssemblyVersion.cs

*AssemblyVersion.cs* controls the version of PrtgAPI.dll visible to other .NET assemblies. *AssemblyVersion.cs* uses the first two digits of the version (major, minor). This allows minor updates to PrtgAPI DLLs to be swapped in place, without requiring recompilation

## PrtgAPI.psd1

*PrtgAPI.psd1* controls the version of PrtgAPI that is displayed within PowerShell. *PrtgAPI.psd1* uses the first three digits of the version (major, minor, build). It is critical the PrtgAPI.psd1 version match the NuGet version; otherwise, PowerShell will not be able to detect the module when installed under the *Program Files\WindowsPowerShell\Modules* path.