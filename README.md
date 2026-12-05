# Acer Control

**[Installation guide →](INSTALL.md)**

Acer Control is an open-source Windows toolkit for controlling and investigating
supported Acer Nitro laptops. It provides PowerShell command-line tools and an
installable .NET Windows service for CPU and GPU fan control and monitoring,
static RGB keyboard lighting, and performance profile management.

The tools communicate with Acer's `AcerGamingFunction` WMI firmware interface
and local services used by NitroSense. The repository also includes Acer service
enumeration, privacy and network analysis, and experimental NitroSense key
remapping. Tested and built on an Acer Nitro AN17-42.

> [!CAUTION]
> These tools write model-specific firmware settings. Incorrect fan or profile
> settings can affect system temperature, noise, performance, and stability.
> Confirm compatibility with your exact laptop and keep Acer firmware and
> drivers available before making changes.

This is an independent project and is not affiliated with or endorsed by Acer.
See [MANUFACTURER.md](MANUFACTURER.md) for attribution details.

## Compatibility

General compatability with other Acer hardware is unknown as these tools were
built and run on personal equipment with other OS customizations. Github issue
submissions are encouraged. Pull-requests for other Acer hardware compatability
tweaks are also encouraged.

## Choose a Tool

| Path | Purpose | Main requirement |
|---|---|---|
| [Installable service](installable_service/README.md) | Persistent fan, keyboard, and profile control with startup/resume restoration and authenticated local clients | Windows x64, .NET 10 SDK to build, administrator access to install |
| [`acer-control.ps1`](acer-control.ps1) | Direct elevated firmware control and recovery without installing the custom service | Windows PowerShell 5.1 and `root\wmi:AcerGamingFunction` |
| [`acer-fan-control.ps1`](acer-fan-control.ps1) | Set custom fan percentages through AcerAgentService | AcerAgentService on `127.0.0.1:46933` |
| [`acer-performance-profile.ps1`](acer-performance-profile.ps1) | Read or change NitroSense performance profiles through AcerAgentService | AcerAgentService on `127.0.0.1:46933` |
| [`acer-keyboard-led.ps1`](acer-keyboard-led.ps1) | Read or set static keyboard color and brightness | Acer Lighting Service and bundled OpenRGB on `127.0.0.1:6742` |
| [`acer-enumerate-services.ps1`](acer-enumerate-services.ps1) | Identify Windows services likely distributed by Acer | Read-only CIM, file metadata, and signature access |
| [Key remapping tools](key-remap/README.md) | Detect and experimentally remap the NitroSense key | Interactive Windows desktop session |

See [Scripts Reference](#scripts-reference) for the full comparison and
[Requirements](#requirements) for platform, privilege, firmware, and dependency
details. To build and install the service, see [INSTALL.md](INSTALL.md).

## Installable Service

The service is the primary path for persistent control. It runs as
`LocalSystem`, serializes firmware operations, stores desired settings in the
registry, restores them after startup and resume, and exposes an authenticated
API only on `127.0.0.1:46934`.

Once it is installed ([INSTALL.md](INSTALL.md)), control it without elevation
under the default ACLs from the `installable_service` directory:

```powershell
.\acer-service-control.ps1 status
.\acer-service-control.ps1 fan 50 60
.\acer-service-control.ps1 fan auto
.\acer-service-control.ps1 keyboard color 0411FF brightness 50
.\acer-service-control.ps1 profile next
```

The optional Python 3.10+ client provides the same commands:

```powershell
acer-service-control status
```

Full control, persistence, and API details are in the
[service README](installable_service/README.md) and
[API reference](installable_service/docs/api.md).

## Direct Firmware Control

Use the direct script as an elevated recovery path or when the custom service
is not installed:

```powershell
.\acer-control.ps1 status
.\acer-control.ps1 fan auto
.\acer-control.ps1 fan 50 60
.\acer-control.ps1 keyboard color "0411FF" brightness 50
.\acer-control.ps1 profile Balanced
```

Hardware commands are executed through inbox Windows PowerShell 5.1 because
`Get-WmiObject` is not available in PowerShell 7. The script relaunches itself
in the required host and requests elevation when necessary.

See [Operational Constraints](#operational-constraints) before combining this
script with NitroSense or the service.

## Requirements

This section covers the installable service under `installable_service/` and the
PowerShell scripts in the repository. Build and installation prerequisites are
in [INSTALL.md](INSTALL.md#prerequisites).

### Common Platform Requirements

- A modern 64-bit Windows installation supported by .NET 10. The service
  publishes for `win-x64` and uses Windows-only WMI, registry, service-control,
  and power-event APIs.
- A supported Acer laptop. Hardware-control features depend on Acer firmware,
  drivers, and model capabilities; they are not portable to non-Acer systems.
- Windows PowerShell 5.1 for the root scripts. `acer-control.ps1` explicitly
  relaunches itself through the inbox `powershell.exe` when started from
  PowerShell 7.
- An execution policy that permits local scripts. If scripts are blocked, use a
  suitable persistent policy such as `RemoteSigned`, or launch a trusted script
  explicitly with `powershell.exe -ExecutionPolicy Bypass -File <script>`.
- Local TCP ports used below must not be occupied by unrelated applications.

### Service Runtime Requirements

- `root\wmi:AcerGamingFunction` must exist and expose the methods used for fan,
  keyboard, profile, and sensor control.
- The Acer ACPI/WMI firmware driver that provides `AcerGamingFunction` must
  remain installed and enabled.
- The service account is `LocalSystem`. It must be able to read and write
  `HKLM\SOFTWARE\AcerControl\Service`.
- The API token must exist at `%ProgramData%\AcerControl\api-token`.
- Loopback HTTP on `127.0.0.1:46934` must be available. No external listener or
  firewall exception is required.
- Profile availability is firmware-dependent. Eco may require battery power;
  Turbo may require AC power.

The published service is self-contained, so no separate .NET runtime is needed
on the target computer. The service does **not** require AcerAgentService, Acer
Lighting Service, or a separately installed OpenRGB server because it accesses
`AcerGamingFunction` directly.

### Service Clients

**PowerShell client** (`installable_service\acer-service-control.ps1`):

- The `AcerControlService` service installed and running.
- Loopback access to the configured API port, default `127.0.0.1:46934`.
- Read access to `%ProgramData%\AcerControl\api-token`.
- Windows PowerShell 5.1 or PowerShell 7 with `Invoke-RestMethod`.
- No administrator elevation under the default installer ACLs.
- Optional environment overrides: `ACER_CONTROL_BASE_URL` and
  `ACER_CONTROL_TOKEN_FILE`.

**Python client** (`installable_service\clients\python`):

- Python 3.10 or newer.
- No third-party runtime packages; HTTP and JSON handling use the Python
  standard library.
- The installed and running service, loopback API access, and API-token read
  access described above.

### Build Dependencies

Service dependencies:

| Dependency | Version | Purpose |
|---|---:|---|
| `Microsoft.AspNetCore.App` | .NET 10 shared framework reference | Kestrel HTTP API and hosting APIs |
| `Microsoft.Extensions.Hosting.WindowsServices` | 10.0.4 | Windows Service Control Manager integration |
| `System.Management` | 10.0.4 | Acer WMI firmware access and power-resume events |

Test-only dependencies:

| Dependency | Version |
|---|---:|
| `Microsoft.NET.Test.Sdk` | 17.14.1 |
| `Microsoft.AspNetCore.Mvc.Testing` | 10.0.4 |
| `xunit` | 2.9.3 |
| `xunit.runner.visualstudio` | 3.1.4 |
| `coverlet.collector` | 6.0.4 |

## Scripts Reference

This table covers every PowerShell script in the project.

| Script | Purpose | Interface | Privilege | Local port | Other requirements |
|---|---|---|---|---:|---|
| `acer-control.ps1` | Direct fan, keyboard, profile, and status control | **WMI only**: `root\wmi:AcerGamingFunction` and its Acer firmware driver | Administrator; self-elevates through UAC | None | Inbox Windows PowerShell 5.1 for `Get-WmiObject` |
| `acer-enumerate-services.ps1` | Identify running services likely distributed by Acer using names, paths, binary metadata, and signatures | Read-only CIM and file metadata | Normal user | None | Can optionally include stopped or lower-confidence candidates and emit JSON |
| `acer-fan-control.ps1` | Set custom CPU/GPU fan percentages through Acer's local API | **AcerAgentService** (`AASSvc`) | Normal user under the standard Acer service configuration | 46933 | AcerAgentService must expose the local `FAN_CONTROL` JSON protocol |
| `acer-keyboard-led.ps1` | Read or set static keyboard color and brightness | **AcerLightingService** and its bundled OpenRGB server | Normal user | 6742 | OpenRGB protocol v3+ and an `AcerECKeyboard Device` or compatible Acer keyboard controller |
| `acer-performance-profile.ps1` | Read, select, or cycle performance profiles | **AcerAgentService** (`AASSvc`) | Normal user under the standard Acer service configuration | 46933 | Eco/Turbo availability depends on power source and firmware |
| `key-remap\detect-nitrosense-key.ps1` | Identify keyboard scan codes, including the NitroSense key | None | Normal interactive user | None | Interactive desktop; `user32.dll`; dynamically compiles a keyboard hook with `Add-Type` |
| `key-remap\nitrosense-key-task-manager.ps1` | Remap the NitroSense key to Task Manager | None | Normal interactive user | None | Interactive desktop; `user32.dll`, `taskmgr.exe`, `WScript.Shell` COM, CIM process queries, current-user Startup-folder access, and Windows PowerShell 5.1 |
| `installable_service\acer-service-control.ps1` | Control the installed Acer Control Service API | **AcerControlService** | Normal user under default ACLs | 46934 | Read access to `%ProgramData%\AcerControl\api-token` |
| `installable_service\build-all.ps1` | Restore and build all service projects | None | Normal user | None | .NET 10 SDK |
| `installable_service\scripts\Publish-AcerControlService.ps1` | Test and publish the service executable | None | Normal user | None | .NET 10 SDK, NuGet restore access or cached packages; outputs a self-contained `win-x64` executable |
| `installable_service\scripts\Install-AcerControlService.ps1` | Install, configure, and start AcerControlService | Installs **AcerControlService** | Administrator | 46934 must be free | `sc.exe`, `icacls.exe`; write access to Program Files, ProgramData, HKLM, and Service Control Manager. See [INSTALL.md](INSTALL.md) |
| `installable_service\scripts\Uninstall-AcerControlService.ps1` | Stop and remove AcerControlService | Removes **AcerControlService** | Administrator | None | `sc.exe`; `-Purge` also removes persisted HKLM settings |

### Script Notes

#### `acer-control.ps1`

- Uses `Get-WmiObject` against `root\wmi:AcerGamingFunction`; this cmdlet is
  supplied by Windows PowerShell 5.1.
- Requests administrator access when needed and displays a UAC prompt.
- Uses `%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe` for
  elevated/direct WMI execution.
- Does not require `AcerControlService` and does not update its persisted
  desired state.
- Does not require Acer Lighting Service or OpenRGB.

#### `acer-fan-control.ps1` and `acer-performance-profile.ps1`

- Connect only to `127.0.0.1:46933`; remote network access is not required.
- Require AcerAgentService to be running and accepting its `ACER`-framed JSON
  protocol.
- Will fail if `AASSvc`/AcerAgentService is disabled, stopped, incompatible, or
  port 46933 is unavailable.
- Profile and fan support remains dependent on the laptop model, BIOS, power
  source, and Acer firmware.

#### `acer-keyboard-led.ps1`

- Connects only to the OpenRGB server at `127.0.0.1:6742`.
- Requires Acer Lighting Service to start its bundled OpenRGB server.
- Requires OpenRGB protocol version 3 or newer for brightness control.
- Requires the server to enumerate the Acer keyboard as `AcerECKeyboard Device`
  or a compatible Acer keyboard controller.
- Supports uniform static color and brightness; available effects and zones
  depend on the hardware/controller.

#### NitroSense key utilities

- Must run in the signed-in user's interactive desktop session; a Windows
  service session cannot receive the same low-level keyboard events.
- `detect-nitrosense-key.ps1` dynamically compiles a small C# keyboard-hook
  helper through `Add-Type`.
- `nitrosense-key-task-manager.ps1 --install` creates a current-user Startup
  shortcut and launches a hidden Windows PowerShell process. It does not install
  a Windows service or require administrator access.
- Endpoint-security software may restrict global keyboard hooks, dynamic
  `Add-Type` compilation, hidden PowerShell startup, or Task Manager launch.

### Dependency Legend

- **WMI only** means the tool talks directly to Acer firmware through
  `root\wmi:AcerGamingFunction` and does not require an Acer user-mode control
  service or OpenRGB.
- **AcerAgentService (`AASSvc`)** provides Acer's loopback `ACER`-framed JSON
  API on port 46933.
- **AcerLightingService** starts Acer's bundled OpenRGB server on port 6742.
- **AcerControlService** is the custom service built from `installable_service/`;
  its authenticated HTTP API listens on port 46934 by default. The service
  executable itself uses `root\wmi:AcerGamingFunction` directly.

## Operational Constraints

- Do not run competing fan, profile, or keyboard controllers concurrently unless
  their interaction is understood. NitroSense, Acer services, the custom
  service, and standalone scripts can overwrite one another's settings.
- Changing a performance profile can reset fan mode or custom fan targets. The
  service restores in profile, fan, keyboard order.
- Firmware writes are model-specific and may be rejected even when the interface
  exists.
- Suspend/resume, reboot, Acer software, BIOS updates, or driver updates can
  reset hardware state.
- Keep Acer firmware/ACPI drivers and the BIOS current using packages intended
  for the exact laptop model.

## Acer Services Identified on This Laptop

The following Acer user-mode services were detected on this Nitro AN17-42. A
service listed here is not necessarily a hardware controller; several provide
inventory, telemetry, or application support only.

| Service | Hardware component or role |
|---|---|
| `AASSvc` | CPU/GPU temperatures, utilization, clocks, fan RPM and performance profiles; NVIDIA GPU modes and overclock levels; keyboard function controls; DTS audio modes; USB-C/DisplayPort monitoring |
| `AcerARTAIMMXDriverService` | Webcam processing package helper for Acer HD camera effects |
| `AcerARTAIMMXService` | Webcam detection and Media Foundation processing, including background blur and eye-contact effects |
| `AcerCCAgentSvis` | Battery health, calibration, charging limits and adaptive charging; also supports Care Center storage-health tooling |
| `AcerDeviceEnablingServiceV2` | No direct hardware control confirmed; monitors power/display transitions and brokers Acer enrollment, consent, and telemetry state |
| `AcerDeviceInfoAgentService` | No direct hardware control identified; collects device and system inventory |
| `AcerDIAgentSvis` | No direct hardware control identified; provides Acer Device Info inventory services |
| `AcerEZSvc` | No direct hardware control identified; local backend for Acer Experience Zone |
| `AcerLightingService` | Keyboard RGB zones, brightness, static colors, and lighting effects through bundled OpenRGB |
| `AcerPixyService` | Webcam multimedia and image-processing features in the Acer Pixy/ART-AIMMX package |
| `AcerQAAgentSvis` | Powered USB charging while off and battery restrictions; display BlueLight Shield settings |
| `AcerServiceSvc` | No direct hardware control identified; inventories drivers and applications and provides Acer update/warranty support |

`AcerAirplaneModeController` is a separate kernel driver rather than a user-mode
service. It handles the airplane-mode key and wireless-radio state events.

### Service Startup and Restoration Behavior

The following is a read-only snapshot from September 5, 2026. All 12 stock Acer
user-mode services listed above were stopped and configured as disabled. Four
enabled scheduled tasks still attempted to start disabled Acer services at boot
or logon:

| Scheduled task | Trigger and account | Action | Observed behavior |
|---|---|---|---|
| `AcerDeviceInfoAgentServiceDelayStart` | Boot plus 15 seconds, `SYSTEM` | `sc start AcerDeviceInfoAgentService` | Last run returned `0x422` (`ERROR_SERVICE_DISABLED`) |
| `DelayStartCareCenter2` | Any-user logon plus 1 minute | `C:\Program Files\AcerCCAgent\Launcher.exe AcerCCAgentSvis` | Last run returned `0x422` |
| `DelayStartDeviceInfo2` | Any-user logon plus 1 minute | `C:\Program Files\AcerDIAgent\Launcher.exe AcerDIAgentSvis` | Last run returned `0x422` |
| `DelayStartQuickAccess2` | Any-user logon plus 1 minute | `C:\Program Files\AcerQAAgent\Launcher.exe AcerQAAgentSvis` | Last run returned `0x422` |

These tasks do not re-enable or reinstall a disabled service; they only request
that an existing service start. Their failure is therefore expected while the
target service remains disabled. `NitroSenseLauncher` was present but disabled.
The enabled `StorPSCTL` logon task starts Acer's SSD/storage utility and was not
observed creating or starting an Acer service.

Disabling or deleting only the service registry keys is not durable removal.
Signed Acer/ULIC PnP software-component packages remain installed in the Windows
Driver Store and are bound to devices on this laptop. Their INF files contain
`AddService` directives that can recreate the following registrations during a
driver reinstall, device re-enumeration, OEM repair, or Windows Update:

- `AASSvc`, `AcerLightingService`, `AcerARTAIMMXDriverService`,
  `AcerARTAIMMXService`, `AcerPixyService`, `AcerDeviceEnablingServiceV2`,
  `AcerEZSvc`, and `AcerServiceSvc` are declared as automatic services by their
  installed INF packages.
- `AcerCCAgentSvis`, `AcerDIAgentSvis`, and `AcerQAAgentSvis` are also declared
  as automatic services and have the logon tasks shown above.
- `AcerDeviceInfoAgentService` is declared as demand-start and has the boot task
  shown above.

No Acer-related entries were found in the inspected `Run`, `RunOnce`, Explorer
policy-run, Active Setup, Winlogon, Session Manager, shell delayed-load, or WMI
permanent-event-consumer locations. The current-user Startup shortcut installed
by `nitrosense-key-task-manager.ps1` starts only the key-remapping script and
contains no service creation, configuration, or start command.

The repository's `AcerControlService` is separate from these stock components.
It is registered as an automatic `LocalSystem` service (not delayed by default;
see [INSTALL.md](INSTALL.md#startup-timing)) so it can restore managed fan,
keyboard, and performance-profile settings at startup. It does not depend on the
stock Acer scheduled tasks or software-component packages.

## Test

Run the service tests:

```powershell
Set-Location .\installable_service
dotnet test .\AcerControl.sln
```

Run the Python client tests from the same directory:

```powershell
$env:PYTHONPATH = (Resolve-Path .\clients\python\src)
py -3 -m unittest discover -s .\clients\python\tests -v
```

## Privacy and Scope

The custom AcerControlService and its clients use loopback communication and do
not implement cloud endpoints or outbound telemetry. The stock Acer software
analyzed in this repository has separate network behavior documented in
[PRIVACY.md](PRIVACY.md).

Hardware and service findings were collected on an Acer Nitro AN17-42 and may
not apply to other models, BIOS versions, drivers, or Acer software releases.
The evidence and limitations are documented in
[acer_analysis.md](acer_analysis.md).

## Documentation

- [Installation](INSTALL.md)
- [Installable service](installable_service/README.md)
- [Service API](installable_service/docs/api.md)
- [Service registry reference](installable_service/REGISTRY.md)
- [Experimental key remapping](key-remap/README.md)
- [Privacy findings](PRIVACY.md)
- [Manufacturer attribution](MANUFACTURER.md)
- [Project and third-party licenses](LICENSES.md)

## License

Project-authored work is available under the [MIT License](LICENSE), subject to
the exclusions and third-party terms described in [LICENSES.md](LICENSES.md).
