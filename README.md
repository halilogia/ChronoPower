# ⚡ ChronoPower

> **Modern, intelligent power scheduler for Windows — countdowns, scheduled times, idle detection, wake timers, and system tray control.**

[![Release](https://img.shields.io/badge/Release-v1.0.0-success.svg?style=flat-square&logo=github)](https://github.com/halilogia/ChronoPower/releases/tag/v1.0.0)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](LICENSE)
[![.NET 9](https://img.shields.io/badge/.NET-9.0%20Windows-512BD4?style=flat-square&logo=dotnet)](ChronoPower.csproj)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=flat-square&logo=windows)](ChronoPower.csproj)

---

## Screenshot

![ChronoPower Main Window](screenshots/main.png)

## Features

- **Flexible Scheduling Modes (`Models/ScheduleMode.cs`):**
  - **Countdown:** Trigger a power action after a specified duration (hours / minutes).
  - **Specific Time:** Trigger at a chosen wall-clock time (`HH:mm`).
  - **Idle Detection (`Services/IdleDetector.cs`):** Automatically act when the user is away from the keyboard/mouse.
- **Supported Power Actions (`Models/PowerAction.cs`, `Services/PowerService.cs`):**
  - Shutdown, Sleep, Restart, Hibernate, and Lock Screen.
- **Grace-Period Warning System:**
  - Visual and audio warning before execution with options to cancel or postpone.
- **Automatic Wake Timers:**
  - Schedule Windows wake timers to resume from sleep after a set duration.
- **Modern Dark UI & System Tray:**
  - Clean WPF dark interface (`MainWindow.xaml`) with minimize-to-tray background operation and one-click restore.

## Tech Stack

- **Framework:** .NET 9.0 (`net9.0-windows`)
- **UI:** WPF (Windows Presentation Foundation) + Windows Forms (system tray integration)
- **Architecture:** MVVM (`ViewModels/`, `Models/`, `Services/`, `Converters/`)
- **System APIs:** Win32 P/Invoke for power management, idle detection, and wake timers

## Installation & Quick Start

### Prerequisites

- Windows 10 or Windows 11
- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)

### Build & Run

```powershell
git clone https://github.com/halilogia/ChronoPower.git
cd ChronoPower

# Build in Release mode
dotnet build -c Release

# Run the application
dotnet run
```

## Project Structure

```text
.
├── ChronoPower.csproj      # .NET 9 WPF project file
├── App.xaml / App.xaml.cs  # Application entrypoint
├── MainWindow.xaml(.cs)    # Main UI window
├── Models/                 # PowerAction, ScheduleMode
├── Services/               # IPowerService, PowerService, IdleDetector, AppIconGenerator
├── ViewModels/             # MainViewModel, RelayCommand, ViewModelBase
├── Converters/             # BoolToVisibilityConverter
├── screenshots/            # Application screenshots
└── LICENSE                 # GNU General Public License v3.0
```

## Documentation

| Document | Description |
| :--- | :--- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Layers, Win32 P/Invoke APIs, and MVVM architecture |
| [DESIGN.md](DESIGN.md) | Visual design system and component specifications |
| [ROADMAP.md](ROADMAP.md) | Planned versions, feature goals, and milestones |
| [CHANGELOG.md](CHANGELOG.md) | Release history (SemVer) |
| [KNOWLEDGE.md](KNOWLEDGE.md) | Engineering memory, ADRs, and gotchas |
| [TASKS.md](TASKS.md) | Active sprint tasks and backlog |
| [SKILLS.md](SKILLS.md) | Agent guidelines and Definition of Done |

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](LICENSE) for details.
