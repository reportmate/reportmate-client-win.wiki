# Getting started

The shortest path from a bare Windows machine to a device visible in your
ReportMate dashboard. You need administrator rights and the URL of a running
ReportMate API.

## 1. Install osquery

The agent shells out to `osqueryi.exe` for most of its raw data.

```powershell
winget install --id osquery.osquery --silent --accept-package-agreements --accept-source-agreements
```

The agent expects it at `C:\Program Files\osquery\osqueryi.exe`. If yours is
elsewhere, set `OsQueryPath` — see [[Configuration]].

## 2. Install the agent

Download `ReportMate-<version>.msi` from the
[releases](https://github.com/reportmate/reportmate-client-win/releases) page
and install it.

```powershell
msiexec /i ReportMate-<version>.msi /qn
```

Releases are unsigned. For fleet deployment, sign the payload with your own
certificate first — see [[Installation]].

## 3. Point it at your API

```powershell
New-Item -Path 'HKLM:\SOFTWARE\ReportMate' -Force | Out-Null
Set-ItemProperty -Path 'HKLM:\SOFTWARE\ReportMate' -Name 'ApiUrl' -Value 'https://reportmate.example.com'
```

If your API requires a client passphrase or an API key, add them too:

```powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\ReportMate' -Name 'Passphrase' -Value '<passphrase>'
Set-ItemProperty -Path 'HKLM:\SOFTWARE\ReportMate' -Name 'ApiKey' -Value '<key>'
```

## 4. Check what the agent sees

```powershell
managedreportsrunner.exe info -v
```

This prints the device id, serial number, resolved API URL, whether osquery is
available and which version. If `Serial Number` is empty or the API URL says
`NOT SET`, stop here and fix that first — the agent refuses to register a
device without a real hardware serial.

## 5. Do a first collection

Start small, without transmitting:

```powershell
managedreportsrunner.exe --run-module inventory --collect-only -vv
```

Then a real check-in:

```powershell
managedreportsrunner.exe --run-modules inventory,system -vv
```

A successful run logs the payload size, the POST to `/api/v1/events`, and the
device serial used for routing. The device should now appear in the dashboard.

## 6. Let the schedule take over

The installer already registered the collection tasks. Confirm them:

```powershell
Get-ScheduledTask -TaskName 'ReportMate*' | Select-Object TaskName, State, LastRunTime
```

From here the machine reports on its own: security-relevant modules hourly,
software and inventory every four hours, and a full sweep overnight. The
schedule is described in [[Installation]].

## If nothing arrives

- Look at `C:\ProgramData\ManagedReports\logs\reportmate-*.log`.
- Check whether the payload was written anyway:
  `C:\ProgramData\ManagedReports\cache\<timestamp>\event.json`.
- Re-send it: `managedreportsrunner.exe transmit -v`.

[[Troubleshooting]] covers the failure modes the code actually produces.
