# Installation

This guide covers how to install Decronymer on different operating systems.

## Table of Contents
- [Windows Installation](#windows-installation)
- [Linux Installation](#linux-installation)
- [macOS Installation](#macos-installation)
- [Building from Source](#building-from-source)
- [Portable Installation](#portable-installation)
- [Verifying Installation](#verifying-installation)

## Windows Installation

### Method 1: Using the Installer (Recommended)

1. Visit the [Decronymer Releases](https://github.com/rFarinha/Decronymer/releases) page
2. Download the latest `decronymer-setup.exe`
3. Run the installer file and follow the on-screen instructions
4. Optional settings during installation:
   - Create a desktop shortcut
   - Create a Start menu shortcut
   - Start Decronymer when Windows starts

After installation, Decronymer will start automatically and appear in your system tray.

### Method 2: Portable Version

1. Download the ZIP file from the [Releases](https://github.com/rFarinha/Decronymer/releases) page
2. Extract the ZIP to any location on your computer
3. Run `Decronymer.exe` from the extracted folder

## Linux Installation

### Debian/Ubuntu-based Distributions

1. Download the latest `.deb` package from the [Releases](https://github.com/rFarinha/Decronymer/releases) page
2. Install using:
   ```bash
   sudo dpkg -i decronymer_x.x.x_amd64.deb
   sudo apt-get install -f  # Install dependencies if needed
   ```

### Red Hat/Fedora-based Distributions

1. Download the latest `.rpm` package from the [Releases](https://github.com/rFarinha/Decronymer/releases) page
2. Install using:
   ```bash
   sudo rpm -i decronymer_x.x.x_x86_64.rpm
   ```

### Adding to Startup (Linux)

To make Decronymer start automatically on login:

1. Open your desktop environment's startup applications manager
2. Add a new entry:
   - Name: Decronymer
   - Command: decronymer
   - Comment: Acronym notification tool

## macOS Installation (NOT TESTED!)

Currently, macOS users need to build from source:

1. Follow the [Building from Source](#building-from-source) instructions below
2. For Apple Silicon (M1/M2) Macs, make sure to build with `--arch=arm64`
3. For Intel Macs, use `--arch=x64`

## Building from Source

Prerequisites:
- [Node.js](https://nodejs.org/) (version 14 or higher)
- npm (included with Node.js)
- Git

Steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/rFarinha/Decronymer.git
   cd Decronymer
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Build for your platform:
   ```bash
   # Build for all platforms
   npm run make
   
   # Build for specific platform
   npm run make:mac-x64     # Intel Mac
   npm run make:mac-arm64   # Apple Silicon Mac
   ```

4. Find the built package in the `out` directory

## Portable Installation

For environments where you can't install software or need a portable version:

1. Build from source as described above
2. Use the unpacked version in the `out` directory
3. Copy this directory to a USB drive or network location

## Verifying Installation

To verify that Decronymer is running correctly:

1. Look for the Decronymer icon in your system tray (usually in the bottom-right corner on Windows, top-right on macOS and most Linux distributions)
2. Right-click the icon to see the menu options
3. Test by copying an acronym from the included example files (by default, SpaceX.txt is activated)

If you encounter any issues, see the [Troubleshooting](./Troubleshoot.md) page.
