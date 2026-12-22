> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

<p align="center">
  <img src="docs/logo-centered.svg" width="392" alt="Recycle Tray">
</p>

<p align="center">
  <strong>Your Windows Recycle Bin, right in the system tray.</strong>
</p>

<p align="center">
  <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Rust-000000?style=flat-square&amp;logo=rust&amp;logoColor=white" alt="Rust" height="20"></a>
  <a href="https://www.microsoft.com/windows/"><img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Windows" height="20"></a>
  <a href="https://github.com/Sanceilaks/recycle-tray-rs/releases/latest"><img src="https://img.shields.io/github/v/release/Sanceilaks/recycle-tray-rs?style=flat-square" alt="Latest release" height="20"></a>
  <a href="https://github.com/Sanceilaks/made-in-russia-badge"><img src="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal.svg" alt="Made in Russia" height="20"></a>
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#start-with-windows">Start with Windows</a> ·
  <a href="#build-from-source">Build from source</a>
</p>

A compact Rust reimplementation of [recycle-tray](https://github.com/isc30/recycle-tray). It keeps the Recycle Bin within reach without leaving an icon on your desktop.

<p align="center">
  <img src="./assets/prev.png" alt="Recycle Tray screenshot" />
</p>

## Features

- Puts a Recycle Bin icon in the system tray.
- Opens the Recycle Bin in Windows Explorer.
- Lets you empty the Recycle Bin from the tray menu.
- Lets you exit directly from the tray menu.

**Platform:** Windows only. The published release targets x86_64 Windows (MSVC).

## Download

1. Go to the [latest release](https://github.com/Sanceilaks/recycle-tray-rs/releases/latest).
2. Download the Windows ZIP archive and extract it.
3. Run `recycle-tray-rs.exe`.

## Usage

Right-click the tray icon to open its menu:

| Action | Description |
| --- | --- |
| Open | Opens the Recycle Bin in Explorer. |
| Empty | Permanently empties the Recycle Bin without confirmation. |
| Exit | Closes Recycle Tray. |

> [!CAUTION]
> The **Empty** action does not ask for confirmation.

## Start with Windows

1. Press **Win + R**.
2. Type `shell:startup` and press Enter.
3. Create a shortcut to `recycle-tray-rs.exe` in the folder that opens.

## Build from source

On Windows, with the Rust MSVC toolchain and the required build tools installed:

```powershell
git clone https://github.com/Sanceilaks/recycle-tray-rs.git
cd recycle-tray-rs
cargo build --locked --release
.\target\release\recycle-tray-rs.exe
```

## Credits

Inspired by [isc30/recycle-tray](https://github.com/isc30/recycle-tray) and reimplemented in Rust.

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
