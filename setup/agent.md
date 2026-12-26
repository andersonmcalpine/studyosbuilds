# Setting Up StudyOS With an Agent

Give this file to your AI coding agent and tell it the address of this repository. Everything below is written for the agent.

## Your Job

Install StudyOS on this computer and help your user connect their own AI account. Read the [README](../README.md) first. Tell your user what you are about to do before you change anything.

## Hard Rules

- Never turn off or weaken Gatekeeper, SmartScreen, antivirus or any other system protection.
- Never remove quarantine or download markers to get past a warning.
- Never ask your user for a password, sign-in code or API key, and never let them paste one into the chat. They type these into the app, the browser or the system prompt themselves.
- Never read StudyOS credential files or other files that hold keys.
- Stop and ask if anything does not match this file, including the system, the file names or the checksum.
- Never delete an existing StudyOS data folder.

## 1. Check the Computer

On a Mac:

```sh
uname -s
sysctl -n hw.optional.arm64
sw_vers -productVersion
```

The second command must print `1`. Intel Macs are not supported. Dictation needs macOS 15 or later, but the rest of the app can still be installed on an older version if your user agrees.

On Windows, in PowerShell:

```powershell
(Get-CimInstance Win32_Processor).Architecture
[System.Environment]::OSVersion.Version
```

The first command must print `9`, which is x64. For any other value, including `12` for ARM, stop and ask. On any other operating system, stop.

## 2. Find the Release

The downloads are public, so no GitHub account is needed. Open the latest release of this repository and note the version and file names.

## 3. Download the Release

Download two files into a new, empty folder: `SHA256SUMS.txt` and the installer for this computer.

- Mac: `StudyOS-VERSION-arm64.dmg`
- Windows: `StudyOS-VERSION-x64-setup.exe`

Both are at `https://github.com/andersonmcalpine/studyosbuilds/releases/latest/download/FILE`. Save them in a folder named `studyosdownload`.

## 4. Verify the Checksum

On a Mac:

```sh
shasum -a 256 studyosdownload/StudyOS-*-arm64.dmg
cat studyosdownload/SHA256SUMS*
```

On Windows:

```powershell
Get-FileHash .\studyosdownload\StudyOS-*-x64-setup.exe -Algorithm SHA256
Get-Content .\studyosdownload\SHA256SUMS*
```

The hash must match the line for that exact file name. Capital and small letters do not matter. If it differs or the file is not listed, do not open the installer. Stop and tell your user.

## 5. Install

If StudyOS is already installed, it updates itself, so ask your user before replacing it. Ask them to close it and back up the data folder first:

- Mac: `~/Library/Application Support/StudyOS/data`
- Windows: `%APPDATA%\StudyOS\data`

On a Mac, attach the disk image, copy the app into Applications, then detach it. Use the volume path that the first command prints. If `/Applications/StudyOS.app` already exists, ask before replacing it.

```sh
hdiutil attach -nobrowse studyosdownload/StudyOS-*-arm64.dmg
ditto "/Volumes/VOLUME/StudyOS.app" /Applications/StudyOS.app
hdiutil detach "/Volumes/VOLUME"
open /Applications/StudyOS.app
```

On Windows, start the installer and let your user click through it. Do not run it silently.

```powershell
$setup = (Get-ChildItem .\studyosdownload\StudyOS-*-x64-setup.exe).FullName
Start-Process -FilePath $setup -Wait
```

## 6. Steps Your User Does

Explain each of these and wait. Do not click through them or automate them.

- Mac prompt: if macOS asks whether to open an app downloaded from the internet, click Open.
- Windows warning: if SmartScreen appears, click More info, then Run anyway. No administrator prompt should appear.
- A file downloaded from the command line may not trigger the first warning. That is fine.
- First run: pick what they study and the session length, then click Open StudyOS. Coding questions stay off. If they turn them on later in Settings, under Learning, tell them that these run code on their computer without a sandbox.
- AI account: when StudyOS asks, sign in with a subscription (ChatGPT, GitHub Copilot or Grok), use Claude Code, or add their own API key. The app cannot be used until one is connected.
- Microphone: allow it when the system asks, if they want dictation. The first use downloads a 190 MB speech model.

## 7. Finish

Ask your user to confirm that StudyOS opens and that their AI account shows as connected. Tell them where the download folder is and offer to remove it.
