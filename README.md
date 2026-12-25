# Windows 11 Safe Debloat Script Builder

Interactive browser generator for building clean, auditable Windows 11 PowerShell removal scripts (`Remove-AppxPackage` and `Remove-AppxProvisionedPackage`).

## Design Principles

- **Safe by Default:** Never touches `Microsoft.WindowsStore`, `Microsoft.DesktopAppInstaller` (Winget), or .NET/VCLibs runtime packages.
- **Zero External Scripts:** Generates plain-text PowerShell you can inspect or download directly as a `.ps1` file.

## License

MIT License
