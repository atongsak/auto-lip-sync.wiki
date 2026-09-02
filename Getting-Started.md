## Contents
1. [Requirements](https://github.com/atongsak/auto-lip-sync/wiki/Getting-Started#requirements)
2. [Install System Dependencies](https://github.com/atongsak/auto-lip-sync/wiki/Getting-Started#install-system-dependencies)
3. [Install the Add-on](https://github.com/atongsak/auto-lip-sync/wiki/Getting-Started#install-the-add-on)
4. [Verify Installation](https://github.com/atongsak/auto-lip-sync/wiki/Getting-Started#verify-installation)

## Requirements
* Blender **5.0+**
* Windows or macOS
* FFmpeg (all platforms)
* eSpeak NG (all platforms)

## Install System Dependencies
Auto Lip Sync requires FFmpeg and eSpeak NG to process audio and generate phoneme data. These dependencies must be installed separately from the Blender add-on.

### Windows
Install **FFmpeg** using one of the following methods:
- **Recommended**: Open PowerShell as an Administrator and run:
```
winget install -e --id Gyan.FFmpeg
```
- Alternative: Download and install FFmpeg manually from the official [FFmpeg Downloads](https://ffmpeg.org/download.html) page.

Install **eSpeak NG** from the official [eSpeak NG Releases](https://github.com/espeak-ng/espeak-ng/releases) page:
1. Open the Assets section of the latest release and download `espeak-ng.msi`.
2. Double-click the downloaded `.msi` file to launch the installer.
3. Follow the setup wizard and click Install to complete the installation.

### macOS
Install **FFmpeg** and **eSpeak NG** using Homebrew:
```
brew install espeak-ng
brew install ffmpeg
```

## Install the Add-on
1. Download the latest Auto Lip Sync ZIP archive for your operating system from the [Releases](https://github.com/atongsak/auto-lip-sync/releases) page.
2. In Blender 5.0 or later, open **Edit -> Preferences -> Add-ons**, click the dropdown icon (▼) in the top right corner, select **Install from Disk...**, and choose the downloaded ZIP file. 

Installing the add-on into Blender may take a few moments since the add-on bundles several Python dependencies as wheels that Blender extracts. Once that’s finished, you can see the Auto Lip Sync panel in the 3D Viewport Editor on the right side. 

## Verify Installation
The Auto Lip Sync add-on contains three panels. The first is the Dependency Checker, which verifies that FFmpeg, eSpeak NG, and the bundled Python dependencies for CPU inference are installed correctly. If FFmpeg or eSpeak NG are not indicated as being installed with a checkmark, close Blender, retry installing system dependencies, and reopen Blender. 

Once the dependency checker indicates that everything is installed correctly, we're ready to start using Auto Lip Sync.

<img width="350" alt="Screenshot 2026-09-01 at 9 03 52 PM" src="https://github.com/user-attachments/assets/a9e4dad6-86fb-495a-89f5-09b8c231812a" />
