# Building and releasing

`build.ps1` is the whole build. CI runs it, releases run it, and it is the same
script you run locally.

## Prerequisites

- PowerShell 7 or later. The script refuses to run on Windows PowerShell 5.
- .NET SDK 10. CI pins `10.0.x`; the release workflow uses the preview quality
  channel.
- Windows. The build publishes `win-x64` and signs with `signtool`.

Optional:

- `cimipkg`, which produces both the MSI and the NUPKG. If it is not on `PATH`
  or in the repo root, `build.ps1` downloads the matching
  `cimipkg-win-x64.zip` or `cimipkg-win-arm64.zip` from the latest
  `cimian-pkg` release.
- `nuget` on `PATH`, for the NUPKG step.
- A code-signing certificate in `Cert:\CurrentUser\My`.
- `gh`, for `-CreateRelease`.

## Building

```powershell
.\build.ps1
```

That runs the whole pipeline: version resolution, module-version generation,
`dotnet restore` / `build` / `publish`, the usage tracker, and then MSI, NUPKG
and ZIP into `release/`.

Just the executable, unsigned, for a quick iteration:

```powershell
.\build.ps1 -NoSign -SkipMSI -SkipNUPKG -SkipZIP
```

### Parameters

| Parameter | Default | Effect |
|---|---|---|
| `-Version <string>` | date stamp | Version to build |
| `-Configuration <Release\|Debug>` | `Release` | Build configuration |
| `-Clean` | off | Remove previous artifacts first |
| `-SkipBuild` | off | Reuse the existing `.NET` output |
| `-SkipMSI` | off | Skip the MSI |
| `-SkipNUPKG` | off | Skip the NUPKG |
| `-SkipZIP` | off | Skip the ZIP |
| `-Sign` | off | Force signing |
| `-NoSign` | off | Never sign, even if a certificate is found |
| `-Thumbprint <sha1>` | auto | Use a specific certificate |
| `-ApiUrl <url>` | empty | Bake a default API URL into the installer |
| `-CreateTag` | off | Create and push a date-based git tag |
| `-CreateRelease` | off | Create a GitHub release with `gh` |
| `-Import` | off | Import the built MSI into a downstream deployment repo |
| `-Install` | off | Install the built MSI locally |
| `-Verbose` | off | Verbose output |

## Versioning

Versions are date stamps: `YYYY.MM.DD.HHMM`. The `.csproj` generates one from
the current time when `VersionPrefix` is not supplied, and `build.ps1` passes
an explicit one through `-p:VersionPrefix=`.

Per-module versions are separate. Before compiling, `build.ps1` writes
`src/Generated/ModuleVersions.g.cs` by asking git for the last commit date
touching each module's three files — its processor, its models and its osquery
pack — formatted the same way. A module's `moduleVersion` in the payload
therefore tells you when that module last changed, independent of the client
build. Without a git history the fallback is the current timestamp.

This generated file is why the test project cannot compile before `build.ps1`
has run: the client does not build without it.

## Signing

`Get-SigningCertThumbprint` picks a certificate from `Cert:\CurrentUser\My`,
or you pass `-Thumbprint`. The script resolves `signtool.exe` by walking the
Windows SDK `bin\<version>\<arch>\` directories and validating the PE header of
each candidate, rather than trusting `PATH` — a Developer Command Prompt can
otherwise put an ARM64 `signtool.exe` in front on an x64 host. Timestamping
falls through DigiCert, Sectigo and Entrust.

## Packaging

The MSI and the NUPKG are both produced by `cimipkg` from `build/pkg/` and
`build/nupkg/`. There is no WiX authoring in the repo; everything a WiX custom
action would have done — `PATH`, registry, scheduled tasks, osquery bootstrap —
lives in `build/pkg/scripts/postinstall.ps1`. `build-info.yaml` in each
directory carries the product metadata, with `{{VERSION}}` substituted at build
time and `install_location: C:\Program Files\ReportMate\`.

The MSI payload is assembled from the published executable plus
`usagetracker.exe`, `speedtest.exe`, both `appsettings` files,
`module-schedules.json` and the osquery packs.

## CI

`.github/workflows/ci.yml` runs on pull requests to `main` and pushes to
`main`:

1. Checkout, set up .NET 10, restore the NuGet cache.
2. `.\build.ps1 -NoSign -SkipMSI -SkipNUPKG -SkipZIP -Configuration Release`
3. `dotnet test tests\ReportMate.WindowsClient.Tests\...`

The test step runs after the build for the module-version reason above.

## Releases

`.github/workflows/release.yml` runs on tags matching `v*` or a bare
`YYYY.MM.DD.NNNN` date stamp. It:

1. Checks out with submodules and builds with `.\build.ps1 -NoSign`.
2. Parses the version back out of the produced MSI filename, and captures the
   .NET SDK version, the runner OS and the `cimipkg` version.
3. Generates release notes from the GitHub API, strips contributor
   attribution, and prepends a build-provenance block and appends a signing
   recipe.
4. Uploads every `.msi`, `.nupkg` and `.zip` under `release/`.

**Release artifacts are unsigned.** The workflow passes `-NoSign` explicitly.
Anyone deploying to a fleet is expected to sign the binaries and the installer
with their own certificate; the generated notes carry the `signtool` commands
for doing so.

## Where things land

```
release/
  ReportMate-<version>.msi
  ReportMate-<version>.nupkg
  ReportMate-<version>.zip
```
