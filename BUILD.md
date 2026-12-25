\# OpenRails Enhanced — Developer and Installation Guide



\## 1. Project Status



OpenRails Enhanced is an experimental proof of concept based on Open Rails 1.5.1.



Active development has been discontinued in favor of newer Open Rails versions. The repository remains publicly available for educational purposes, independent development and community contributions.



This is not an official Open Rails release.



\## 2. Prerequisites



\- Windows 10 or Windows 11.

\- Git.

\- .NET 8 SDK.

\- .NET Framework 4.7.2 reference assemblies.

\- An existing, working Open Rails 1.5.1 installation.

\- Shader Model 4.0 compatible graphics hardware.

\- Internet access for initial NuGet dependency restoration.



\## 3. Clone the Repository



Open Command Prompt and execute:



```cmd

git clone --branch enhanced-1.5.1 https://github.com/Ashutosh-dash19/OpenRails-Enhanced.git



cd OpenRails-Enhanced

```



\## 4. Update the Repository



To receive any future changes:



```cmd

git checkout enhanced-1.5.1



git pull --ff-only origin enhanced-1.5.1

```



Commit or stash any local modifications before updating.



After receiving source updates, rebuild the engine and reinstall the modified runtime files.



\## 5. Configure Build Dependencies



Verify that the .NET SDK is installed:



```cmd

dotnet --list-sdks

```



If the required .NET Framework reference assemblies are not already available in the NuGet cache, create a temporary project containing the following XML:



```xml

<Project Sdk="Microsoft.NET.Sdk">

&#x20; <PropertyGroup>

&#x20;   <TargetFramework>net472</TargetFramework>

&#x20;   <AutomaticallyUseReferenceAssemblyPackages>false</AutomaticallyUseReferenceAssemblyPackages>

&#x20; </PropertyGroup>

&#x20; <ItemGroup>

&#x20;   <PackageReference Include="Microsoft.NETFramework.ReferenceAssemblies.net472" Version="1.0.3" PrivateAssets="all" />

&#x20; </ItemGroup>

</Project>

```



Save it as `ORBuildDeps.csproj` in a separate temporary directory and execute the following command from that directory:



```cmd

dotnet restore ORBuildDeps.csproj -p:MSBuildEnableWorkloadResolver=false

```



\## 6. Compile OpenRails Enhanced



Navigate to the cloned repository's `Source\\RunActivity` directory.



Set the following environment variables in Command Prompt:



```cmd

set "ORREF=%USERPROFILE%\\.nuget\\packages\\microsoft.netframework.referenceassemblies.net472\\1.0.3\\build"



set "ORINSTALL=C:\\Open Rails"

```



Replace `C:\\Open Rails` with the actual location of your existing Open Rails 1.5.1 installation.



Restore the dependencies:



```cmd

dotnet restore RunActivity.Enhanced.csproj -p:MSBuildEnableWorkloadResolver=false -p:TargetFrameworkRootPath="%ORREF%" -p:OpenRailsInstallDir="%ORINSTALL%" -p:NuGetAudit=false

```



Compile the engine:



```cmd

dotnet build RunActivity.Enhanced.csproj --no-restore -c Release -p:MSBuildEnableWorkloadResolver=false -p:TargetFrameworkRootPath="%ORREF%" -p:FrameworkPathOverride="%ORREF%\\.NETFramework\\v4.7.2" -p:OpenRailsInstallDir="%ORINSTALL%" -v:minimal

```



The compiled executable should be available in:



```text

Source\\RunActivity\\bin\\Enhanced\\

```



A successful build should report zero compilation errors.



\## 7. Manual Installation



It is strongly recommended to create a separate copy of the original Open Rails 1.5.1 installation for experimental testing.



Close Open Rails before modifying any runtime files.



Back up the following files if present:



\- RunActivity.exe

\- RunActivity.exe.config

\- System.Resources.Extensions.dll

\- Content\\SceneryShader.fx



Copy the newly compiled `RunActivity.exe` into the test installation directory.



Copy `System.Resources.Extensions.dll` from the build output into the same directory.



Copy the modified shader from:



```text

Source\\RunActivity\\Content\\SceneryShader.fx

```



Into the test installation's:



```text

Content\\SceneryShader.fx

```



The shader is compiled by the simulator at runtime.



\## 8. Runtime Assembly Configuration



The custom build requires an assembly binding redirect for System.Resources.Extensions.



Add the following entry inside the existing `assemblyBinding` element in `RunActivity.exe.config`:



```xml

<dependentAssembly>

&#x20; <assemblyIdentity

&#x20;   name="System.Resources.Extensions"

&#x20;   publicKeyToken="cc7b13ffcd2ddd51"

&#x20;   culture="neutral" />

&#x20; <bindingRedirect

&#x20;   oldVersion="0.0.0.0-4.0.1.0"

&#x20;   newVersion="4.0.1.0" />

</dependentAssembly>

```



The redirect above corresponds to the assembly version used during development. Verify the installed DLL version if using a different dependency build.



Preserve all existing runtime settings and assembly binding redirects.



\## 9. Configure Station Lighting



Dynamic station lighting requires a route-specific CSV configuration file.



Create the following file inside the desired route directory:



```text

OpenRails\\StationLights.csv

```



The CSV format is:



```csv

\# tileX,tileZ,x,y,z

\-2347,13105,18,5.48,-550

```



The numerical values above are illustrative and must be replaced with actual route coordinates.



| Field | Description |

|---|---|

| tileX | World tile X coordinate |

| tileZ | World tile Z coordinate |

| x | Local horizontal X coordinate |

| y | Local vertical coordinate |

| z | Local horizontal Z coordinate |



Each row defines one stationary light source.



Light placement must be configured manually using the route's world coordinates. Automatic station detection and universal light placement are not included.



\## 10. Lighting System Specifications



\- Maximum active stationary lights: 50.

\- Light selection distance: 1,200 metres.

\- Individual illumination radius: 30 metres.

\- Spatial light grouping.

\- Nighttime illumination.

\- Balanced overlapping light contributions.

\- Independent locomotive headlight operation.



The selection distance does not guarantee visible illumination at that distance under every rendering configuration.



\## 11. Testing



Launch Open Rails from the separate test installation.



Verify the following:



\- Simulator startup.

\- Daytime scenery rendering.

\- Nighttime station illumination.

\- Day-to-night and night-to-day texture transitions.

\- Locomotive headlight operation.

\- Rendering performance.



Review Open Rails log files if any errors occur.



\## 12. Restore the Original Simulator



Close Open Rails.



Restore

