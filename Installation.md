# Installation

What the packages contain, where files land, what the post-install script does,
and how to remove it.

## Requirements

- Windows 10 or 11, x64 or ARM64.
- Administrator rights to install.
- [osquery](https://osquery.io/downloads) at
  `C:\Program Files\osquery\osqueryi.exe`. The post-install script checks for
  it and, if missing, attempts `winget install --id osquery.osquery --silent`.
  That step soft-fails: the install still succeeds, but modules that depend on
  osquery collect nothing until osquery is present.
- Network reachability to your ReportMate API.

## Packages

`build.ps1` produces these into `release/`, and the GitHub release for a tag
carries the same set:

| Artifact | Use |
|---|---|
| `ReportMate-<version>.msi` | Primary format. Built by `cimipkg` from `build/pkg/`, not from WiX authoring |
| `ReportMate-<version>.nupkg` | Chocolatey-compatible package |
| `ReportMate-<version>.zip` | Portable archive for manual deployment |

GitHub releases are built **unsigned**. Sign the binaries and the installer
with your own code-signing certificate before distributing them in an
enterprise — the release notes include a `signtool` recipe.

Install the MSI silently:

```powershell
msiexec /i ReportMate-<version>.msi /qn
```

## Install locations

`C:\Program Files\ReportMate\`

| File | What it is |
|---|---|
| `managedreportsrunner.exe` | The agent |
| `usagetracker.exe` | Per-user foreground/active time tracker |
| `speedtest.exe` | Ookla CLI, used by the network module's quality check |
| `appsettings.yaml` | Config, copied to `ProgramData` at install time |
| `appsettings.template.yaml` | Untouched reference copy |
| `module-schedules.json` | Drives scheduled-task creation |
| `osquery\enabled-modules.json`, `osquery\modules\*.json` | Query packs |

`C:\ProgramData\ManagedReports\`

| Path | What it is |
|---|---|
| `appsettings.yaml` | The config the agent actually reads |
| `osquery\` | Runtime copy of the query packs |
| `cache\` | Per-collection module JSON and `event.json` |
| `logs\` | Rolling log plus per-transmission payload copies |
| `config\`, `data\` | Created by the installer |
| `usagetracker\` | Per-user usage counters |

The installer also appends `C:\Program Files\ReportMate` to the machine `PATH`
and broadcasts `WM_SETTINGCHANGE`, so a new terminal can call
`managedreportsrunner.exe` directly.

## What post-install does

1. Verifies the payload actually contains `managedreportsrunner.exe`,
   `usagetracker.exe`, `appsettings.yaml` and `module-schedules.json`, and
   fails the install loudly if any is missing.
2. Adds the install directory to `PATH`.
3. Enables process telemetry for usage tracking: first tries
   `auditpol /set /subcategory:"Process Creation" /success:enable`, and falls
   back to enabling `Microsoft-Windows-Kernel-Process/Operational` (and
   `/Analytic`) with `wevtutil`.
4. Reads `HKLM\SOFTWARE\Config\ReportMate` for a managed `ApiUrl` and
   `Passphrase`, then writes defaults and any supplied values to
   `HKLM\SOFTWARE\ReportMate`.
5. Creates the `ProgramData` directory tree and grants SYSTEM full control.
6. Copies `appsettings.yaml` and the osquery packs to `ProgramData`, verifying
   the module count.
7. Removes any existing ReportMate scheduled tasks and registers the current
   set.
8. Checks for osquery and installs it via `winget` if absent.
9. Runs an immediate `--run-modules inventory,system` so the device appears in
   the dashboard right away.

The pre-install script disables the scheduled tasks and kills
`managedreportsrunner.exe`, `usagetracker.exe` and any `osqueryi.exe` child
first. If a binary stays locked the installer engine defers replacement to the
next reboot, which leaves the registry and Add/Remove Programs claiming the new
version while the task keeps firing the old binary. Preventing exactly that is
why the script exists.

## Scheduled tasks

All four collection tasks run as `SYSTEM` at highest privilege, hidden, with a
30-minute execution limit, three restarts five minutes apart, and only when a
network is available.

| Task | Modules | Trigger | Extra arguments |
|---|---|---|---|
| `ReportMate Hourly Collection` | security, network, management, identity, hardware | Every hour, random delay up to 55 min | `--storage-mode quick` |
| `ReportMate 4-Hourly Collection` | applications, inventory, system, peripherals | Every 4 hours, random delay up to 55 min | — |
| `ReportMate Daily Collection` | hardware | Daily, random delay up to 120 min | `--storage-mode deep` |
| `ReportMate All Modules Collection` | all nine except installs | Daily at 04:00, random delay up to 120 min | `--storage-mode deep` |
| `ReportMate User Session Tracker` | — | At logon, plus a daily watchdog | runs `usagetracker.exe` |

The random delays matter. Pinning every device to the same absolute clock
concentrated a fleet's check-ins into the first minutes of each hour and pushed
uploads past the ingress; each device now draws its own offset within the
window.

The all-modules task carries `-StartWhenAvailable` and
`-DontStopIfGoingOnBatteries` that the others do not, because a once-daily
overnight trigger has no second chance — a portable device asleep through the
window would otherwise never run a full collection.

The session tracker task uses a `BUILTIN\Users` (`S-1-5-32-545`) group
principal at limited run level, so it runs as whichever user logged on, with no
elevation. A named mutex inside the tracker makes the daily watchdog trigger a
no-op when it is already running.

Edit `module-schedules.json` in the install directory and re-run the task
installer to change any of this.

## Verifying

```powershell
Get-ScheduledTask -TaskName 'ReportMate*' | Select-Object TaskName, State
```

```powershell
managedreportsrunner.exe info -v
```

```powershell
managedreportsrunner.exe --run-modules inventory,system -vv
```

## Uninstalling

Uninstall the MSI as normal. The bundled task-removal script unregisters:

- `ReportMate Hourly Collection`
- `ReportMate 4-Hourly Collection`
- `ReportMate Daily Collection`
- `ReportMate All Modules Collection`

It deliberately does not fail the uninstall if a task cannot be removed. The
session-tracker task, `HKLM\SOFTWARE\ReportMate`, and everything under
`C:\ProgramData\ManagedReports\` are left in place; remove them by hand if you
want a clean machine.
