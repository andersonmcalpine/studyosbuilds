# StudyOS

StudyOS is a desktop study app with an AI tutor that teaches from your own course files. You give it lecture slides, readings and past exams, and it turns them into courses, units and lessons that you approve. It then teaches each part, checks what you understood and brings it back for review later.

This repository holds the downloads and the source code for each release.

## Download

Open the [latest release](../../releases/latest) and download the file for your computer. You do not need a GitHub account.

| Computer | File |
| --- | --- |
| Mac with Apple silicon (M1 or newer) | `StudyOS-0.8.0-arm64.dmg` |
| Windows (x64) | `StudyOS-0.8.0-x64-setup.exe` |

The other files on the release page are for updates, apart from the source zip and the checksums. There is no version for Intel Macs.

If you would rather have an AI coding agent do the setup, give it [setup/agent.md](setup/agent.md).

## Install on a Mac

1. Open the `.dmg` file and drag StudyOS into Applications.
2. Open StudyOS from Applications and click Open when macOS asks.

## Install on Windows

The installer is not signed, so Windows may warn you about it.

1. Run the `.exe` file.
2. If you see "Windows protected your PC", click More info, then Run anyway.
3. StudyOS installs for your user account and needs no administrator password.

## First Run

1. Choose This Computer to keep your courses and notes on your machine.
2. Pick what you study and how long you like a session to be.
3. Click Open StudyOS.
4. Open Settings, then AI Accounts, and connect your own AI account. You can sign in with ChatGPT, GitHub Copilot or Grok, use Claude Code if you already have it, or paste an API key.
5. Add your course files and check the plan it suggests.

StudyOS does not come with an AI account or key, so usage is billed by whichever service you connect.

## Updates

StudyOS checks this repository for a new version when it starts and every six hours. When one is ready it asks before installing, copies your data folder to a `backups` folder beside it, then closes and reopens. It keeps the two newest backups.

| System | Data folder |
| --- | --- |
| Mac | `~/Library/Application Support/StudyOS/data` |
| Windows | `%APPDATA%\StudyOS\data` |

## Privacy

Your courses, chats and notes are saved on your computer. StudyOS sends your course text and chats to the AI service you connect, web research sends requests out, and update checks go to GitHub. API keys are saved on your computer as plain files that are not encrypted, so do not share your StudyOS folder.

If something breaks, send me the steps that caused it, your app version and your operating system. Please do not send your keys or study records.

## Licence

StudyOS is free software under the GNU Affero General Public License, version 3 only (AGPL-3.0-only). It is a modified version of [LearnHarness](https://github.com/amosblomqvist/learnharness) by Amos Blomqvist and contributors, who do not make or support StudyOS. Each release includes a zip of its source code.
