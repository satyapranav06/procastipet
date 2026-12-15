# ProcrastiPet 🐾

A tiny pixel-art companion for Windows that reacts to focus sessions and browsing habits. ProcrastiPet is built with Electron and a Chrome Manifest V3 extension. It runs locally; browsing status is shared between the extension and desktop app over a WebSocket bound to `127.0.0.1`.

The pet stays on screen in a transparent, always-on-top window. Settings are in a separate window, opened by right-clicking the pet or using its system-tray menu.

## Features

- Four pixel-art pets: cat, dog, rabbit, and penguin, with distinct idle movements.
- Cursor watching, click-to-pet reactions, optional hearts, and an occasional cat-only yarn toy.
- Focus timers for 25 minutes, 50 minutes, or a custom duration, with pause and resume.
- Thought bubbles for the focus countdown and encouragement cards. Pet and owner names personalize the messages.
- Chrome distraction tracking with editable domain list and locally tracked time.
- Local XP and completed-session progress, plus size, animation speed, visibility, and movement settings.
- No accounts, cloud services, or remote analytics.

## Requirements

- Windows 10 or 11
- Node.js 20 or newer (includes npm)
- Google Chrome

## Start the desktop app

Open PowerShell in the project folder and run:

```powershell
cd desktop-pet
npm install
npm start
```

To start it later, use `start.bat` from the project root, or run `npm start` from `desktop-pet`.

The pet appears near the lower-right of the screen. Right-click the pet to open Settings. The tray menu also provides Settings, Show/Hide, and Quit. If the tray icon is under the hidden-icons arrow (`^`), open that tray overflow first. To stop a development run, choose **Quit** from the tray or press **Ctrl+C** in the terminal running it.

## Install the Chrome extension

1. Start ProcrastiPet on the desktop first. It listens on `127.0.0.1:8765` for the extension.
2. In Chrome, open `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select this repository’s `chrome-extension` folder.
5. Pin the ProcrastiPet extension if you want quick access to its popup.

The extension reconnects when the desktop app starts. Its default distraction domains include YouTube, Instagram, Reddit, TikTok, Facebook, X, Twitch, and 9gag. Edit the list in desktop Settings or the extension popup. Domains match their subdomains.

## Settings and controls

- **Right-click the pet:** open desktop Settings.
- **System tray menu:** open Settings, show/hide the pet, or quit.
- **Left-click the pet:** pet it for a species-specific phrase; optional hearts pop out sideways.
- **Drag the pet:** move it to another screen position.
- **Wandering:** off by default. Enable it in Settings to let the pet travel along the screen edges.
- **Focus:** start, pause/resume, or stop a session in desktop Settings or the extension popup.

The pet’s focus timer and encouragement appear in canvas-drawn thought bubbles. The extension sends only active-tab domain and distraction timing to the local desktop app; it does not upload browsing data.

## Package for Windows

From `desktop-pet`, run:

```powershell
npm run dist
```

The Windows installer output is written to `desktop-pet/dist`.

## Push this project to GitHub

The repository URL is `https://github.com/satyapranav06/procastipet.git`. From PowerShell at the project root:

```powershell
git init
git add README.md .gitignore start.bat desktop-pet chrome-extension
git commit -m "Build ProcrastiPet desktop companion"
git branch -M main
git remote add origin https://github.com/satyapranav06/procastipet.git
git push -u origin main
```

If GitHub asks you to authenticate, complete its browser sign-in prompt or use a GitHub-approved credential manager. If `origin` is already configured, skip `git remote add origin`. If the GitHub repository already has a commit (such as an online-created README) and the push is rejected, first run `git pull --rebase origin main`, resolve any conflicts, then run `git push -u origin main`.

## Project layout

```text
desktop-pet/       Electron app, pet canvas, settings, and local WebSocket host
chrome-extension/  Chrome Manifest V3 extension
start.bat          Windows development launcher
README.md          Project and setup guide
```
