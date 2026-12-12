<!-- NAV_START -->
> **Navigation:** [🏠 Code (`main`)](https://github.com/souvik-dey-28/scientific-calculator-dotnet-always-on-top/tree/main) | [📥 `downloads` Branch](https://github.com/souvik-dey-28/scientific-calculator-dotnet-always-on-top/tree/downloads) | [📦 Releases & Assets](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1) | [🌐 Live Web / Download Center](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/) | [📖 `DOWNLOAD.md`](https://github.com/souvik-dey-28/scientific-calculator-dotnet-always-on-top/blob/main/DOWNLOAD.md) | [🚀 Unified Hub](https://github.com/souvik-dey-28/TCS-Scientific-Calculator)
>
> **Direct Assets (`v1.0.1`):** [⬇️ Setup (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) · [⬇️ Installer (.MSI)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) · [⬇️ Portable (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) · [⬇️ Chrome Extension (.ZIP)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) · [🌐 Open Web Calculator](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
<!-- NAV_END -->

# Scientific Calculator — Always on Top (.NET 10 WPF — Windows PC)

A dedicated **Always on Top** Windows desktop (.NET 10 WPF) edition of the TCS iON Scientific Calculator (`../ScientificCalculator`), with a header **On Top / Pin** toggle button enabled by default.

## Download & Install Guide
All ready-to-use Windows x64 binaries are already built in [`dist/`](./dist) (no separate .NET runtime download required):

1. **Setup Installer (`.exe`) — Recommended**
   - File: `dist\ScientificCalculator-AlwaysOnTop-Setup-1.0.1-win-x64.exe`
   - Installs side-by-side with the standard edition, creates Start Menu & Desktop shortcuts, and supports clean Control Panel uninstall.
2. **Windows Installer (`.msi`)**
   - File: `dist\ScientificCalculator-AlwaysOnTop-1.0.1-win-x64.msi`
   - Per-user install to `%LocalAppData%\Programs\TCS Scientific Calculator Always on Top` (no admin required).
3. **Portable Single-File (`.exe`)**
   - File: `dist\ScientificCalculator-AlwaysOnTop-Portable-1.0.1-win-x64.exe`
   - Double-click to run directly with zero installation.
4. **Local Download Page**
   - Open `dist\download.html` in a browser (or host `dist\` on a static server / GitHub Releases).

### Official Tools (If Rebuilding from Source)
- **.NET 10 SDK**: https://dotnet.microsoft.com/download
- **WiX Toolset v5**: `dotnet tool install --global wix` (https://wixtoolset.org/)

## Build, Test & Package Commands
```powershell
# Run engine unit tests (14 checks)
dotnet run --project Tests\EngineTests.csproj

# Run from source
dotnet run --project ScientificCalculatorAlwaysOnTop.csproj

# Rebuild Portable .exe, .msi, and Setup .exe into dist\
.\build-release.ps1
```

## Folder Structure
```text
scientific-calculator-dotnet-always-on-top/
├── ScientificCalculatorAlwaysOnTop.csproj  # .NET 10 WPF project (distinct product/assembly)
├── App.xaml / App.xaml.cs                  # WPF startup & unhandled exception dialog
├── MainWindow.xaml / .cs                   # Topmost=True window + On Top/Pin header toggle
├── build-release.ps1                       # Test, publish, MSI & Burn Setup release builder
├── Assets/
│   ├── Sprite.png                          # TCS header button sprite sheet
│   └── app.ico                             # Multi-size Windows application icon
├── Engine/
│   └── CalculatorEngine.cs                 # C# port of oscZenoedited.js math engine
├── installer/
│   ├── Package.wxs                         # WiX v5 MSI manifest (unique UpgradeCode)
│   └── Bundle.wxs                          # WiX v5 Burn Setup (.exe) manifest
├── Tests/
│   ├── EngineTests.csproj                  # Console test runner project
│   └── Program.cs                          # 14 automated engine unit tests
├── dist/
│   ├── download.html                       # Browser download page for EXE / MSI
│   ├── ScientificCalculator-AlwaysOnTop-Setup-1.0.1-win-x64.exe
│   ├── ScientificCalculator-AlwaysOnTop-1.0.1-win-x64.msi
│   ├── ScientificCalculator-AlwaysOnTop-Portable-1.0.1-win-x64.exe
│   └── publish-win-x64/                    # Published single-file build folder
├── README.md                               # Markdown guide
└── DOWNLOAD_AND_GUIDE.txt                  # Plain-text download, structure & improvement guide
```

## Future Improvements
1. **Persist Pin & Window Position**: Save `Topmost` state and last screen coordinates (`%LocalAppData%`) across launches.
2. **Opacity Slider**: Add an optional window transparency slider for overlaying on full-screen exams/videos.
3. **Global Hotkey (`Ctrl+Alt+C`)**: Toggle calculator visibility or pin state from any active app.
4. **Code Signing & CI Releases**: Sign `.exe`/`.msi` and publish via GitHub Releases for public download URLs.



## Direct Downloads & Assets (`v1.0.1`)

- **All-in-One Download Portal**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/)
- **Live TCS Web Calculator**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
- **GitHub Releases (All Installers)**: [https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1)

| Download | File Name | Direct Link |
| :--- | :--- | :--- |
| Unified Web & Download Center | Hosted via GitHub Pages | [Open Unified Site](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/) |
| Windows Setup Wizard (`.EXE`) | `TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe` (`49.25 MB`) | [Download Setup .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) |
| Windows Installer (`.MSI`) | `TCS-Scientific-Calculator-1.0.1-win-x64.msi` (`48.46 MB`) | [Download .MSI](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) |
| Windows Portable Always-on-Top (`.EXE`) | `TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe` (`133.29 MB`) | [Download Portable .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) |
| Chrome Extension (`.ZIP`) | `tcs-scientific-calculator-chrome-extension.zip` (`30 KB`) | [Download Extension .ZIP](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) |
| Local Download Card (`.HTML`) | `download.html` | [Download HTML](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/download.html) |

> **Why installers are in Releases & `downloads` branch:** GitHub rejects commits containing files over `100 MB` (Portable `.EXE` is `133.29 MB`), so binaries are served directly through **GitHub Releases** and linked from [`downloads`](https://github.com/souvik-dey-28/scientific-calculator-dotnet-always-on-top/tree/downloads) & [`DOWNLOAD.md`](./DOWNLOAD.md).