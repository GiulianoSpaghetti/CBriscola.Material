---
name: cbriscola-dotnet-build
version: 1.0.0
kind: cli
description: Build CBriscola.Material with the .NET 10 CLI. Use for restoring packages, compiling the Avalonia solution, and producing desktop artifacts.
inputs:
  target: [solution, desktop, library, all]
  configuration: [Debug, Release]
contracts:
  success: "Build completes with zero errors and expected output appears in bin/"
  failure: "Non-zero exit code or compilation errors"
metadata:
  source: https://github.com/GiulianoSpaghetti/CBriscola.Material
---

# CBriscola .NET Build Skill

Use this skill to build the CBriscola Avalonia application in this repository.

## Repository layout

- `CBriscola.slnx` — solution containing both projects
- `CBriscola/CBriscola.csproj` — shared Avalonia library targeting `net10.0`
- `CBriscola.Desktop/CBriscola.Desktop.csproj` — Windows desktop executable targeting `net10.0-windows10.0.26100.0`
- `Directory.Packages.props` — central package versions
- `.github/workflows/dotnet-desktop.yml` — CI build configuration

## Prerequisites

- .NET 10 SDK (`10.0.x`)
- For the Windows desktop target, use Windows or Windows-hosted tooling
- Restore packages from NuGet, including `CardFramework.avalonia`

Do not edit `Directory.Packages.props` unless package-version changes are requested.

## Quick Start

### Restore the solution

```bash
dotnet restore CBriscola.slnx
```

### Build the solution

```bash
dotnet build CBriscola.slnx --configuration Debug
```

For a release build:

```bash
dotnet build CBriscola.slnx --configuration Release
```

### Build only the shared library

```bash
dotnet build CBriscola/CBriscola.csproj --configuration Debug
```

### Build the Windows desktop application

```bash
dotnet build CBriscola.Desktop/CBriscola.Desktop.csproj --configuration Release
```

The standard Windows desktop build may run on the local platform. The repository CI uses ARM64 Windows as follows:

```bash
dotnet build CBriscola.Desktop/CBriscola.Desktop.csproj --configuration Release --runtime win-arm64 --property:UseMonoRuntime=false
```

In PowerShell, use `-r win-arm64 -p:UseMonoRuntime=false` if preferred.

### Restore then build

```bash
dotnet restore CBriscola.slnx
dotnet build CBriscola.slnx --configuration Debug --no-restore
```

### Clean and rebuild

```bash
dotnet clean CBriscola.slnx
dotnet build CBriscola.slnx --configuration Debug
```

## Expected outputs

- Library: `CBriscola/bin/{Configuration}/net10.0/`
- Desktop: `CBriscola.Desktop/bin/{Configuration}/net10.0-windows10.0.26100.0/`
- CI Windows ARM64 artifact: `CBriscola.Desktop/bin/Release/net10.0-windows10.0.26100.0/`

Do not commit `bin/` or `obj/` directories.

## Troubleshooting

### SDK not found

Verify that .NET 10 is installed:

```bash
dotnet --version
dotnet --list-sdks
```

Install or select SDK `10.0.x` as needed.

### NuGet restore failure

Check network access and NuGet configuration, then retry:

```bash
dotnet restore CBriscola.slnx --force --no-cache
```

The central package versions in `Directory.Packages.props` must remain consistent across Avalonia packages.

### Windows targeting or ARM64 failure

Run the project on a Windows host or GitHub-hosted `windows-latest` runner and use:

```bash
dotnet build CBriscola.Desktop/CBriscola.Desktop.csproj -c Release -r win-arm64 -p:UseMonoRuntime=false
```

### Missing native libraries

The desktop project includes native assets for HarfBuzzSharp and SkiaSharp. Prefer restoring the project first and avoid manually deleting native-package directories unless investigating a stale build.

### Slow build

Use incremental or non-restore builds:

```bash
dotnet build CBriscola.slnx --configuration Debug --no-restore
```

## Guardrails

- Run commands from the repository root
- Prefer `CBriscola.slnx` over individual projects for complete builds
- Preserve the central package-management setup
- Do not treat `.github/workflows/dotnet-desktop.yml` as cross-platform: it targets Windows ARM64
- Do not modify `.axaml`, `.cs`, package versions, or assets unless the task explicitly requires it
