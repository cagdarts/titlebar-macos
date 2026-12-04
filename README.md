# TitleBar

**See what you're working on, and jump to any window, from the menu bar.**

macOS hides window titles behind app names, and windows on other desktops are out of sight. TitleBar puts the title of the window you're in right in the menu bar, and one click shows every open window on every desktop, so you can get back to the right one without hunting through Mission Control.

<p align="center">
  <img src="docs/menu-bar.png" alt="TitleBar in the macOS menu bar showing the frontmost window's title" width="220"><br><br>
  <img src="docs/window-list.png" alt="TitleBar's window list, grouped by desktop and app" width="229">
</p>

<p align="center">
  <a href="https://github.com/cagdarts/titlebar-macos/releases/latest/download/TitleBar.zip"><b>⬇ Download TitleBar for macOS</b></a><br>
  Free · Open source · Notarized by Apple · macOS 13 or later
</p>

## Features
- **The current window's title, always visible.** The menu bar shows the title of the window you're in, not just the app name.
- **Every window, on every desktop.** One click lists all your open windows, grouped by desktop and then by app.
- **Jump straight there.** Click a window to switch to its desktop and bring it to the front.
- **Browser-aware.** For Brave and Chrome, you see the page title instead of "Brave Browser".
- **Remembers other desktops.** Titles from desktops you've visited stay in the list after you switch away.
- **Light on your Mac.** It lives only in the menu bar (no Dock icon) and uses very little CPU when idle.

## Download and install
1. [Download `TitleBar.zip`](https://github.com/cagdarts/titlebar-macos/releases/latest/download/TitleBar.zip) from the latest release.
2. Unzip it and move **TitleBar.app** to your **Applications** folder.
3. Open TitleBar. It's signed and notarized, so macOS opens it without security warnings.
4. When asked, turn on **Accessibility** for TitleBar in **System Settings → Privacy & Security → Accessibility**, then relaunch it.

**Optional:** turn on **Screen Recording** for TitleBar too, so it can show titles on desktops you haven't visited yet. It never captures your screen.

All versions are on the [Releases page](https://github.com/cagdarts/titlebar-macos/releases).

## Privacy
TitleBar collects nothing, sends nothing, and tracks nothing.
- Window titles are read on your Mac and kept in memory only, never saved to disk.
- No network connections, analytics, telemetry or third-party SDKs.
- Permissions are used only to read window titles and focus the window you click.

Read the full [privacy policy](PRIVACY.md), or check the code yourself: it's all in one file, [`Sources/TitleBarApp.swift`](Sources/TitleBarApp.swift).

## Open source
TitleBar is free and open source under the [MIT License](LICENSE). Bug reports, ideas and pull requests are welcome: [open an issue](https://github.com/cagdarts/titlebar-macos/issues).

## Build from source
You need macOS 13 or later and Xcode.

```bash
git clone https://github.com/cagdarts/titlebar-macos.git
cd titlebar-macos
./install.sh
```

`install.sh` builds a Release copy, installs it to `/Applications` and launches it.

To build, sign, notarize and zip a release (needs a Developer ID certificate and a `TitleBarNotarization` notarytool keychain profile):

```bash
fastlane mac direct
```

### Project structure
- `Sources/TitleBarApp.swift`: the whole app (SwiftUI `MenuBarExtra` and the Accessibility API)
- `Resources/`: compiled app icon
- `assets/` and `generate_icon.py`: icon source and the Python/Pillow script that draws it
- `TitleBar.xcodeproj`, `Info.plist`, `TitleBar.entitlements`: Xcode project and app metadata
- `install.sh`: local build and install
- `fastlane/`: release automation

## License
[MIT](LICENSE) © 2026 Çağdaş Ağırtaş
