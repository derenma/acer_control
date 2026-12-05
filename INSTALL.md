# Installing Acer Control

This guide covers building, installing, and removing the installable
`AcerControlService` and its clients. The root PowerShell scripts need no
installation; see [README.md](README.md#requirements) for what each one requires.

> [!CAUTION]
> These tools write model-specific firmware settings. Confirm compatibility with
> your exact laptop before installing. See [README.md](README.md).

## Prerequisites

### Build machine

| Requirement | Version/details | Purpose |
|---|---|---|
| Windows | 64-bit, supported by .NET 10 | The service uses Windows-only WMI, registry, service-control, and power-event APIs |
| .NET SDK | 10.x, x64 | Restore, compile, test, and publish `AcerControl.sln` |
| PowerShell | Windows PowerShell 5.1 or PowerShell 7 | Run the build, publish, install, and uninstall scripts |
| NuGet access | Internet access on first restore, unless packages are already cached | Restore service and test packages |
| Architecture | `win-x64` | Matches the configured runtime identifier and published service |

The published executable is self-contained, so the target computer does **not**
need a separate .NET runtime. The .NET SDK is needed only to build or test from
source.

### Target machine

- A supported Acer laptop that exposes `root\wmi:AcerGamingFunction`, with the
  Acer ACPI/WMI firmware driver installed and enabled.
- An elevated PowerShell session. The installer has
  `#Requires -RunAsAdministrator`.
- The standard Windows utilities `sc.exe` and `icacls.exe`. They are included
  with supported Windows installations.
- Write access to:
  - `%ProgramFiles%\AcerControl`
  - `%ProgramData%\AcerControl`
  - `HKLM\SOFTWARE\AcerControl\Service`
  - Windows Service Control Manager configuration
- TCP port `46934` free on `127.0.0.1`. The port can be changed through the
  `ApiPort` DWORD under `HKLM\SOFTWARE\AcerControl\Service` before service
  startup.
- An execution policy that permits local scripts. If scripts are blocked, use a
  suitable persistent policy such as `RemoteSigned`, or launch a trusted script
  explicitly with `powershell.exe -ExecutionPolicy Bypass -File <script>`.

The service does **not** need AcerAgentService, Acer Lighting Service, or a
separately installed OpenRGB server.

## Build

Run these commands from the `installable_service` directory.

Build all projects:

```powershell
Set-Location .\installable_service
.\build-all.ps1
```

Pass `-Clean` to clean the selected configuration before restoring and building:

```powershell
.\build-all.ps1 -Clean
```

Create the self-contained service package:

```powershell
.\scripts\Publish-AcerControlService.ps1
```

The publish script runs all tests and writes `AcerControlService.exe` to
`artifacts\publish\AcerControlService`. This publish output must exist before
installation; a normal build does not create it.

## Install the Service

From an elevated Windows PowerShell 5.1 or PowerShell 7 session in the
`installable_service` directory:

```powershell
.\scripts\Install-AcerControlService.ps1
```

The installer:

- Stops an existing `AcerControlService` before replacing its files.
- Copies protected binaries to `%ProgramFiles%\AcerControl`.
- Creates a shared local API token at `%ProgramData%\AcerControl\api-token` and
  grants local Users read access. An existing token is kept.
- Creates settings under `HKLM\SOFTWARE\AcerControl\Service`, preserving existing
  values during reinstall.
- Registers `AcerControlService` as an automatic `LocalSystem` service. By
  default it uses fast startup; see [Startup timing](#startup-timing).
- Configures service restart-on-failure actions.
- Waits up to 130 seconds for the service to report healthy.
- Sets fan mode to Auto when no managed fan preference already exists. Existing
  managed fan preferences from an earlier installation are not overwritten.

During installation, service health may briefly report `starting` with the
message `Waiting for the Acer firmware interface.` Installation continues when
`AcerGamingFunction` becomes available and fails if the service is not healthy
within 130 seconds.

The service listens only on `127.0.0.1:46934`. It creates no firewall rule and
accepts no CORS/browser-origin requests.

Do not change the service account from `LocalSystem` unless equivalent WMI,
registry, token-file, and service permissions are configured.

### Startup timing

| Mode | Install command | Windows start type | Settings restored |
|---|---|---|---|
| Fast startup (default) | `.\scripts\Install-AcerControlService.ps1` | Automatic | Within about 20–30 seconds of boot on a typical system |
| Delayed startup | `.\scripts\Install-AcerControlService.ps1 -DelayedStart` | Automatic (Delayed Start) | About 2 minutes after boot |

At startup the service retries the Acer firmware interface every 5 seconds for
about 2 minutes before reporting a degraded state.

Use `-DelayedStart` if fast startup is unreliable on a system, for example if the
Application event log shows repeated `AcerControlService` firmware
initialization failures at boot or the service reports a degraded state after
startup. The start type is set on every install, so pass `-DelayedStart` again
when reinstalling to keep delayed startup.

## Install the Clients

### PowerShell client

`installable_service\acer-service-control.ps1` needs no installation. It requires
the running service, loopback access to the API port, and read access to
`%ProgramData%\AcerControl\api-token`. No elevation is needed under the default
installer ACLs.

### Python client

Requires Python 3.10 or newer, and `pip` with `setuptools` 68 or newer to build
the package. It has no third-party runtime dependencies.

From the repository root:

```powershell
py -m pip install .\installable_service\clients\python
```

## Uninstall

From an elevated PowerShell session in the `installable_service` directory:

```powershell
.\scripts\Uninstall-AcerControlService.ps1
```

Desired registry state is retained for reinstall. Pass `-Purge` to also remove
the complete `HKLM\SOFTWARE\AcerControl` settings tree. Acer OEM services and
drivers are never modified.

To remove the Python client:

```powershell
py -m pip uninstall acer-control-client
```

## Key Remapping

The experimental NitroSense key remapper installs a current-user Startup shortcut
rather than a service. Its install and removal steps are in
[key-remap/README.md](key-remap/README.md).
