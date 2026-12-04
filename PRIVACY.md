# Privacy Policy

_Last updated: December 4, 2026_

TitleBar is a macOS menu bar app that shows the title of the frontmost window and lists your open windows. This policy explains what the app does and does not do with your data.

## Summary
TitleBar collects nothing, sends nothing, and tracks nothing. Everything happens on your Mac.

## Data the app reads
- **Window titles and app names**, read through the macOS Accessibility API so they can be shown in the menu bar and the window list.
- **Window and desktop (Spaces) layout**, read from macOS so windows can be grouped by desktop.

This information stays in memory while the app runs. Window titles from other desktops are cached in memory so they still show after you switch away; the cache is cleared when the app quits.

## Data the app stores
TitleBar stores one preference on your Mac (`UserDefaults`): whether the Accessibility setup prompt has already been shown. It stores no window titles, history, or personal information on disk.

## Network access
TitleBar makes no network connections. It contains no analytics, telemetry, crash reporting, advertising, or third-party SDKs.

## Permissions
- **Accessibility** (required): used only to read window titles and focus windows you click.
- **Screen Recording** (optional): if granted, macOS exposes window titles on desktops you haven't visited yet. The app does not capture, record, or save screen content.

You can revoke either permission at any time in System Settings → Privacy & Security.

## Sharing
No data is shared with the developer or anyone else, because no data leaves your Mac.

## Open source
TitleBar is open source under the MIT License. You can check this policy against the code at https://github.com/cagdarts/titlebar-macos.

## Changes
Changes to this policy will be published in this file in the repository.

## Contact
Questions? Open an issue at https://github.com/cagdarts/titlebar-macos/issues.
