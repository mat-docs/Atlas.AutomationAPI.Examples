<img src="/images/MotionAppliedLogo.png" width="300" align="right" /><br><br><br>

# Motion Applied **ATLAS Automation API Sample Code**.

ATLAS Automation API allows an external application to control an instance of ATLAS that is currently running.

This solution contains the following samples: 
1. C# application. 
2. MATLAB script.
3. Python script
4. Visual Basic

All sample codes do the same<sup>1</sup>: creating a transient parameter, adding a Waveform Display, then `vCar` and the new parameter to it. 

**Instructions**: Before running, start ATLAS, load a session<sup>1</sup> with parameter `vCar` in it and execute the sample application<sup>2</sup>. 

>**Notes:**
>
><sup>1</sup> The C\# sample code uses an API call to automatically load a session into set (user will need to modify the constant properties `ConnectionString` and `SessionKey` accordingly). Note that connection strings are constructed differently depending on the database targeted, as follows:
>  - For SQL Server: `server=SQLServer\InstanceName;Initial Catalog=databaseName;Trusted_Connection=True;`
>  - For ssn2: `DbEngine=SQLite;Data Source=path\to\file.ssn2;Pooling=false;`
>  - For ssndb: `DbEngine=SQLite;Data Source=path\to\file.ssndb;Pooling=false;`
> 
> <sup>2</sup> You will need to reload the session after each run, as the same transient parameter cannot be added twice. 

ATLAS Automation API is available as a Nuget package to registered users from the **[Motion Applied Nuget Repository](https://github.com/mat-docs/packages)**.

<br>

# .NET 8 and .NET 10

ATLAS 11.6 onwards runs on **.NET 10**; earlier versions (ATLAS 11.4.4.349-W47 to 11.5.x) run on **.NET 8**.

The public API is unchanged: comparing `MAT.Atlas.Automation.Api.dll` and `MAT.Atlas.Automation.Client.dll` between ATLAS 11.5.4.869 and 11.6.1.100 shows no differences in types, method signatures, properties or enum values. Code that only calls the Automation API therefore needs no source changes. What changes is the runtime and the packages around it, so anything in *your own* project that depends on the runtime needs attention (see below).

| | .NET 8 (ATLAS 11.4.4 - 11.5.x) | .NET 10 (ATLAS 11.6 onwards) |
|---|---|---|
| **C#** | Default. `dotnet restore` then `dotnet build`. Uses the `Atlas.AutomationAPI` NuGet package. | Needs the .NET 10 SDK. Run `dotnet restore -p:TargetFramework=net10.0-windows` then `dotnet build -p:TargetFramework=net10.0-windows --no-restore`. Uses the `Atlas.AutomationAPI` NuGet package. |
| **Python** | No change. | Uses the runtime configuration in the ATLAS install folder, so it follows ATLAS to .NET 10. See notes below. |
| **MATLAB** | No change. | `HelloWorld.m` also loads `Microsoft.Extensions.ObjectPool.dll` from the ASP.NET Core 10 shared framework, which `System.ServiceModel` needs. |
| **VBA** | No change. | See [COM Interface](#com-interface). |

## Migrating from .NET 8 to .NET 10

1. **Upgrade ATLAS** to 11.6.1.100 or later. The machine running your client needs the .NET 10 runtime.
2. **Leave your Automation API calls as they are.** No method, parameter or enum changes are needed.
3. **Review everything else your client depends on**, as these are where problems come from:
    - **C#**: change the target framework to `net10.0-windows` and use the latest `Atlas.AutomationAPI` package. Your own third-party packages, and any package versions pinned for .NET 8, may need updating to versions that support .NET 10. Building needs the .NET 10 SDK.
    - **Python**: `pythonnet` loads the runtime named in `MAT.Atlas.Host.runtimeconfig.json` from the ATLAS install folder (see `load(...)` at the top of `program.py`), so keep that path pointing at the installed ATLAS. Use a `pythonnet` release that supports .NET 10 (the sample works with 3.0.5).
    - **MATLAB**: your MATLAB release must be able to host .NET 10 assemblies. Before the `NET.addAssembly` calls for the Automation DLLs, load `Microsoft.Extensions.ObjectPool.dll` as shown at the top of `HelloWorld.m`. Without it you get `Could not load file or assembly 'Microsoft.Extensions.ObjectPool, Version=10.0.0.0'`.
    - **COM / VBA**: re-register the Automation libraries after upgrading, as described below.
    - **Other languages / hosts**: any host process that loads the Automation DLLs must be able to run .NET 10 assemblies and resolve their dependencies (`System.ServiceModel.*` 10.x, `Microsoft.Extensions.ObjectPool`).
4. **Re-run your client against a loaded session** and check the results, as the API is unchanged but the runtime underneath it is not.

### Troubleshooting

| Error | Cause and fix |
|---|---|
| `Could not load file or assembly 'System.ServiceModel.Primitives'` (C#) | Package versions do not match the runtime. Use the latest `Atlas.AutomationAPI` package for your target framework. |
| `Could not load file or assembly 'Microsoft.Extensions.ObjectPool, Version=10.0.0.0'` (MATLAB, other hosts) | Load `Microsoft.Extensions.ObjectPool.dll` from `C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App\10.x` before the Automation DLLs. |
| `RuntimeError: Failed to create a .NET runtime (coreclr)` (Python) | The runtime in `MAT.Atlas.Host.runtimeconfig.json` is not installed, or `DOTNET_ROOT` points to an install that does not contain it. |
| `ConnectionFailedException` | ATLAS is not running or has not finished starting. Wait for the ATLAS window to open and retry. |

# COM Interface

A subset of the Automation API are exposed as COM objects. 

This example references the following libraries:
- MAT_Atlas_Automation_Client
- MAT_Atlas_Automation_Api
  
N.B. before these can be used they first must be registered. 

## Registering COM Libraries

The following DLLs need to be registered to allow the WCF API to be usable from COM (and thus
VBA):
- MAT.Atlas.Automation.Client
- MAT.Atlas.Automation.Api

If you are upgrading ATLAS 10 and plan to use the latest automation DLLs you must unregister previous registrations first. 

N.B. registration is not required to use the WCF API from C#, MATLAB or Python.

## .NET 10
Applicable from **ATLAS 11.6.1.100 onwards**. Registration follows the same steps as .NET 6/8 below.

## .NET 8
Applicable from **ATLAS 11.4.4.349-W47 onwards**
 
## .NET 6
Applicable from **ATLAS 11.2.3.465 onwards**
### Register
- Download dscom.exe from the release page (https://github.com/dspace-group/dscom, with this library you can register assemblies and classes for COM and programmatically generate TLBs at runtime)
- Run cmd.exe *as administrator*, change directory location to  dscom.exe location

- Register MAT.Atlas.Automation.Api.dll with the commands below.
```
.\dscom.exe tlbexport "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Api.dll" --out "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Api.tlb"
.\dscom.exe tlbregister "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Api.tlb"
```

- Register MAT.Atlas.Automation.Client.dll with the command below.
```
.\dscom.exe tlbexport "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Client.dll" --out "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Client.tlb"
.\dscom.exe tlbregister "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Client.tlb"
```

- Change directory location to `C:\Windows\System32`
- Register both libraries to the registry with regsvr32
```
cd C:\Windows\System32\
.\regsvr32.exe "C:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Api.comhost.dll"
.\regsvr32.exe "C:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Client.comhost.dll"
```

### Unregister
- Run cmd.exe *as administrator*
- Change directory location to dscom.exe location
- UnRegister MAT.Atlas.Automation.Api.dll and MAT.Atlas.Automation.Client.dll with the commands below.
```
.\dscom.exe tlbunregister "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Api.tlb"
.\dscom.exe tlbunregister "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Client.tlb"
```

- Change directory location to `C:\Windows\System32`
- Unregister both libraries from the registry with regsvr32
```
cd C:\Windows\System32
.\regsvr32.exe /u "C:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Api.comhost.dll"
.\regsvr32.exe /u "C:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Client.comhost.dll"
```
### Debug and Run
- Launch ATLAS 10
- Load a Session into Set 1 via the Session Browser
- Open HelloWorld.Vba.xlsm
- Go to the Developer tab
- Select Visual Basic
- Double click the HelloWord under Modules to open
- Add breakpoints in and click the Atlas 10 Hello World button or press F5 to start debugging

## Prior To ATLAS 11.2.3.465 (.NET 4)
### Register
- Run cmd.exe as administrator
- Change directory to the location of regasm.exe (Registration Assembly Tool)
N.B. this can be found in the .Net Framework 4 installation folder. This version number may
vary depending upon the exact .Net version installed.
- Register MAT.Atlas.Automation.Api.dll and MAT.Atlas.Automation.Client.dll with the command below.
```
.\regasm "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Api.dll" /register /tlb /codebase
.\regasm "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Client.dll" /register /tlb /codebase
```

### Unregister
- Run cmd.exe as administrator
- Change directory to the location of regasm.exe (Registration Assembly Tool)
N.B. this can be found in the .Net Framework 4 installation folder. This version number may
vary depending upon the exact .Net version installed.
- Unregister MAT.Atlas.Automation.Api.dll and MAT.Atlas.Automation.Client.dll with the command below.
```
.\regasm "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Api.dll" /unregister /tlb
.\regasm "c:\Program Files\McLaren Applied Technologies\ATLAS 10\MAT.Atlas.Automation.Client.dll" /unregister /tlb
```

### Debug and Run
- Launch ATLAS 10
- Load a Session into Set 1 via the Session Browser
- Open HelloWorld.Vba.xlsm
- Go to the Developer tab
- Select Visual Basic
- Double click the HelloWord under Modules to open
- Add breakpoints in and click the Atlas 10 Hello World button or press F5 to start debugging
