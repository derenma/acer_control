# Changelog

Notable changes to this project are documented in this file. Entries are
grouped by date because the project does not yet publish numbered releases.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-12-05

### Added

- `-DelayedStart` option for `Install-AcerControlService.ps1`. It registers
  `AcerControlService` as Automatic (Delayed Start), the previous startup
  behavior, for systems where the Acer firmware interface is not ready early in
  boot. See [INSTALL.md](INSTALL.md#startup-timing).
- [INSTALL.md](INSTALL.md), a single guide for prerequisites, building,
  installing the service and its clients, startup timing, and uninstalling.
- A link to the installation guide at the top of [README.md](README.md).

### Changed

- **Faster settings restore after boot.** The installer now registers
  `AcerControlService` as Automatic instead of Automatic (Delayed Start) by
  default. On the test system, keyboard lighting and other saved settings are
  restored within about 20–30 seconds of boot instead of 2–3 minutes.
- At startup the service retries the Acer firmware interface every 5 seconds for
  about 2 minutes (previously about 25 seconds) before reporting a degraded
  state, to allow for the firmware becoming ready later in boot.
- The installer waits up to 130 seconds (previously 60) for the service to report
  healthy, matching the longer startup retry window.
- `acer-control.ps1 fan status` no longer shows a Mode column with the
  placeholder "Not independently verified". The firmware has no mode readback,
  so Mode is shown only right after `fan auto`, `fan max`, or a custom fan
  request.
- Install, build, and uninstall steps moved out of [README.md](README.md) and
  [installable_service/README.md](installable_service/README.md) into
  [INSTALL.md](INSTALL.md).
- [README.md](README.md) now contains the requirements and the services and
  tools reference. The two overlapping script tables were combined into one
  Scripts Reference table, which also adds `build-all.ps1`.

### Removed

- `REQUIREMENTS.md` and `SERVICES_AND_TOOLS.md`. Their content is now in
  [README.md](README.md) and [INSTALL.md](INSTALL.md).

### Fixed

- The service documentation stated a 60-second installation timeout; it now
  matches the installer's 130 seconds.
