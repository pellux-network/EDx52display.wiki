# Getting Started

## Download & Installation

1. Download the latest release zip from the [Releases](https://github.com/pellux-network/EDx52display/releases/latest) page.
2. Unzip it to a location of your choice (e.g., `C:\Games\`).
3. If you haven't changed Elite Dangerous' journal path and don't want to disable any pages, simply run the included `.exe`. Your MFD should immediately begin loading.

If your journal file location is changed or you wish to disable any pages, see the [Configuration](./Configuration.md) page.

> **To close the app:** Right-click its icon in the system tray and click `Quit`.

## For Developers

- Build the app by running `release.ps1` or:
  ```
  go build -v -o EDx52display.exe
  ```
  (Requires the latest version of Go.)

- You can clone the repo or download its zip and use this method to get the latest changes described in the [changelog](https://github.com/pellux-network/EDx52display/blob/master/CHANGELOG.md).

---
