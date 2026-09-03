# Configuration

Every setting the agent reads, where it can be set, and what it does. All of
this is built in `BuildConfiguration()` in `src/Program.cs` and consumed
through `ReportMateClientConfiguration`.

## Precedence

Sources are layered lowest to highest. A value set in a later source wins.

1. Built-in defaults compiled into the binary.
2. `C:\ProgramData\ManagedReports\appsettings.yaml` (optional).
3. Environment variables prefixed `REPORTMATE_`.
4. `HKLM\SOFTWARE\ReportMate` — the standard registry key.
5. `HKLM\SOFTWARE\Config\ReportMate` — the policy / CSP key, highest precedence.

If `ReportMate:ApiUrl` is still empty after the first three layers, the agent
also checks the bare environment variables `REPORTMATE_API_URL`, `API_URL` and
`SERVER_URL`, in that order.

A `appsettings.json` shipped next to the binary is not part of this chain —
YAML in `ProgramData` is the file the agent actually reads at runtime.

## Settings

Registry value names are what you write under `HKLM\SOFTWARE\ReportMate` or
`HKLM\SOFTWARE\Config\ReportMate`. Config keys are the YAML path, and the
environment variable is that path with `:` replaced by `__` and prefixed
`REPORTMATE_`.

| Registry value | Config key | Default | Effect |
|---|---|---|---|
| `ApiUrl` | `ReportMate:ApiUrl` | *(empty)* | Base URL of the ReportMate API. Required — with no value the HTTP client has no base address and every request fails |
| `ServerUrl` | `ReportMate:ApiUrl` | — | Policy-key alias for `ApiUrl`. Only recognised under `SOFTWARE\Config\ReportMate` |
| `DeviceId` | `ReportMate:DeviceId` | *(auto)* | Overrides the derived device id. Normally left unset |
| `ApiKey` | `ReportMate:ApiKey` | *(empty)* | Sent as the `X-API-Key` request header |
| `Passphrase` | `ReportMate:Passphrase` | *(empty)* | Sent as the `X-Client-Passphrase` header and embedded in the payload metadata. Used by servers that restrict which clients may report |
| `CollectionInterval` | `ReportMate:CollectionIntervalSeconds` | `3600` | Recorded in the registry at install time. The scheduled tasks, not this value, drive when collection happens |
| — | `ReportMate:MaxDataAgeMinutes` | `30` | A `run` without `--force` is skipped if the last successful run was more recent than this |
| `ApiTimeoutSeconds` | `ReportMate:ApiTimeoutSeconds` | `300` | Configured API timeout. Note the `HttpClient` registered in DI sets its own 5-minute timeout |
| `MaxRetryAttempts` | `ReportMate:MaxRetryAttempts` | `3` | Attempts per transmission before giving up |
| `OsQueryPath` | `ReportMate:OsQueryPath` | `C:\Program Files\osquery\osqueryi.exe` | Path to the osquery shell |
| `OsQueryConfigPath` | `ReportMate:OsQueryConfigPath` | `C:\ProgramData\ManagedReports\osquery` | Set by the installer. Module query files are read from `<this>\modules\` |
| `CompressPayload` | `ReportMate:CompressPayload` | `true` | Gzip the request body. Set to `false` to send uncompressed. The client also falls back to uncompressed on its own if the server answers a compressed body with HTTP 400 |
| `DebugLogging` | `ReportMate:DebugLogging` | `false` | Forces Serilog to Debug level regardless of `--verbose` |
| `SkipCertificateValidation` | `ReportMate:SkipCertificateValidation` | `false` | Testing only |
| `LogLevel` | `Logging:LogLevel:Default` | `Information` | Default log level |
| `CimianIntegrationEnabled` | `ReportMate:CimianIntegrationEnabled` | `true` | Enables managed-install log collection in the installs module |
| — | `ReportMate:UserAgent` | `ReportMate/1.0` | Fallback user agent. In practice the client sends `ReportMate/<assembly version>` |
| — | `ReportMate:LogDirectory` | `C:\ProgramData\ManagedReports\logs` | Where the rolling log file is written |
| — | `ReportMate:DataDirectory` | `C:\ProgramData\ManagedReports` | Working data root |
| — | `ReportMate:CacheDirectory` | `C:\ProgramData\ManagedReports\cache` | Payload cache root |
| — | `ReportMate:ConfigDirectory` | `C:\ProgramData\ManagedReports\config` | Config directory created by the installer |
| — | `ReportMate:StorageMode` | `auto` | Default hardware storage-analysis mode. `--storage-mode` overrides it per run |
| — | `Development:Enabled` | `false` | When true, adds a console sink and suppresses the Windows Event Log sink |
| `EnterpriseManaged` | `ReportMate:EnterpriseManaged` | — | Recorded for management tooling; not acted on by the collection path |
| `ConfigurationSource` | `ReportMate:ConfigurationSource` | — | As above |
| `PolicyVersion` | `ReportMate:PolicyVersion` | — | As above |
| `ManagementServer` | `ReportMate:ManagementServer` | — | As above |
| `LastRunTime` | `ReportMate:LastRunTime` | — | Written by the agent after each successful run; read back by the `MaxDataAgeMinutes` check |

Any registry value under those keys that is not in this table is still loaded,
under the config key `ReportMate:<ValueName>`.

### Proxy

Set under a `Proxy` subkey of the registry key, or the `ReportMate:Proxy`
section of the YAML.

| Value | Config key | Default | Effect |
|---|---|---|---|
| `Url` | `ReportMate:Proxy:Url` | *(empty)* | Proxy server URL |
| `Username` | `ReportMate:Proxy:Username` | *(empty)* | Proxy username |
| `Password` | `ReportMate:Proxy:Password` | *(empty)* | Proxy password. Read from YAML only — the registry provider does not read it |
| `BypassOnLocal` | `ReportMate:Proxy:BypassOnLocal` | `true` | Bypass the proxy for local addresses |

## Installer-time environment variables

The `postinstall.ps1` in the package reads these from the process environment
or from a `.env` file placed beside the payload, and writes the corresponding
registry values. They are only consulted during installation.

| Variable | Registry value written |
|---|---|
| `REPORTMATE_API_URL`, or `PROD_API_URL` | `ApiUrl` |
| `REPORTMATE_PASSPHRASE`, or `PROD_PASSPHRASE` | `Passphrase` |
| `REPORTMATE_AUTO_CONFIGURE` | Controls whether auto-configuration runs; default `true` |

## Setting it by policy

Point a machine at an API and give it a passphrase:

```powershell
New-Item -Path 'HKLM:\SOFTWARE\ReportMate' -Force | Out-Null
Set-ItemProperty -Path 'HKLM:\SOFTWARE\ReportMate' -Name 'ApiUrl' -Value 'https://reportmate.example.com'
Set-ItemProperty -Path 'HKLM:\SOFTWARE\ReportMate' -Name 'Passphrase' -Value '<passphrase>'
```

To manage the same settings from an MDM CSP or Group Policy, write them to
`HKLM\SOFTWARE\Config\ReportMate` instead — that key wins over everything else,
so a locally edited value cannot override a managed one.

Confirm what the agent resolved:

```powershell
managedreportsrunner.exe info -v
```

## The YAML file

`C:\ProgramData\ManagedReports\appsettings.yaml` is deployed by the installer
and is safe to edit. It mirrors the config keys above:

```yaml
ReportMate:
  ApiUrl: "https://reportmate.example.com"
  Passphrase: ""
  MaxDataAgeMinutes: 30
  MaxRetryAttempts: 3
  CompressPayload: true
  OsQueryPath: "C:\\Program Files\\osquery\\osqueryi.exe"
  DebugLogging: false
```

Remember that anything in `HKLM\SOFTWARE\ReportMate` overrides the file.
