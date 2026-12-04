# TitleBar macOS App

A macOS menu bar app that shows the frontmost window's title and lists all open windows across all desktops. Built with SwiftUI MenuBarExtra.

<p align="center">
  <img src="docs/menu-bar.png" alt="TitleBar in the macOS menu bar showing the frontmost window's title" width="200"><br><br>
  <img src="docs/window-list.png" alt="TitleBar's window list, grouped by desktop and app" width="290">
</p>

## Features
- Displays the current window title in the menu bar
- Lists all open windows grouped by desktop (macOS Spaces)
- Click any window to switch to its desktop and focus it
- Special handling for browsers (shows page title, not app name)
- Cross-desktop window title caching (visit a desktop once to populate titles)

## Requirements
- macOS with Xcode installed
- **Accessibility** permission — reads window titles (prompted on first launch)

## Install
Build and install to `/Applications`:

```bash
./install.sh
```

## Fastlane
Build, sign, and package for distribution:

```bash
fastlane mac direct
```

## Project Structure
- `Sources/` — Swift source files (entry: `TitleBarApp.swift`)
- `Resources/` — App resources and assets
- `assets/` — Source assets (app icon PNG)
- `generate_icon.py` — Icon generation script (Python/Pillow)
- `TitleBar.xcodeproj` — Xcode project
- `Info.plist`, `TitleBar.entitlements` — App metadata and entitlements
- `install.sh` — Build and install to /Applications
- `fastlane/` — Release automation

## Privacy
TitleBar collects no data and makes no network connections. Window titles are read locally and never leave your Mac. See [PRIVACY.md](PRIVACY.md).

## Contributing
Issues and pull requests are welcome.

## License
[MIT](LICENSE) © 2026 Çağdaş Ağırtaş
