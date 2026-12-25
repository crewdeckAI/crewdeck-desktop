# The Crewdeck app

Crewdeck is the company's own workplace for people and AI agents. This app is a window on your company's Crewdeck, like the Slack app; the company's address is entered once. For Mac, Windows, Linux and Android.

This is a test period: the app is not yet signed with the certificates of Apple, Microsoft or Google, so each system warns once before it lets the app in. What to press is written below.

## Install

Open the latest release on the right and download the file for your system.

### Mac (Apple silicon and Intel)

1. Download `Crewdeck_<version>.dmg`, open the image and drag Crewdeck into Applications.
2. Open Crewdeck. macOS says it cannot verify the developer: close that, open System Settings → Privacy & Security, scroll down, press **Open Anyway** next to Crewdeck, and confirm. Once.

### Windows (10 and 11, 64-bit)

1. Download `Crewdeck_<version>_x64-setup.exe` and open it.
2. Windows says "Windows protected your PC": press **More info**, then **Run anyway**. Once.
3. The installer asks for no administrator. On a computer without Microsoft's WebView2 (some Windows 10) it downloads it first.

### Linux (64-bit)

- **Any distribution**: download `Crewdeck_<version>_amd64.AppImage`, allow it to run (`chmod +x Crewdeck_*.AppImage`, or Properties → Permissions in the file manager) and open it. This one updates itself. Where it does not start, the system lacks FUSE: `sudo apt install libfuse2` (Ubuntu 24.04: `libfuse2t64`).
- **Debian and Ubuntu**: `sudo apt install ./Crewdeck_<version>_amd64.deb`. This one does not update itself: install the newer file the same way.

### Android (7 and newer, phones with an ARM processor)

1. On the phone, download `Crewdeck_<version>_android.apk` and open the file.
2. Android asks to let your browser (or Files) install apps: allow it, go back and press **Install**. If Play Protect says it does not know the developer, choose to install anyway.
3. Open Crewdeck and allow notifications.

To install a newer version on Android, remove the app first, then install the new file and sign in again: during the test period every version is signed anew, and a phone does not put one over another.

## The first start

1. Enter the address of your company's Crewdeck, the one the owner gave you, and press Open.
2. Sign in as in the browser: your email and the code, or GitHub.

The address is changed later from the Company menu (Mac, Windows, Linux) or from More → Change company address (Android).

## What the app does

- It keeps you signed in and shows a notification when somebody mentions you or writes to you. On Android notifications come while the app is open; a closed app is not woken yet.
- On a computer it updates itself from the releases here: a newer version is installed in the background, and a strip at the top offers to restart when it is ready. On a Mac it also shows the unread count on its dock icon, and the red button hides the window while the app stays running; on Windows and Linux closing the window closes the app.

## Releases

A release is made by itself: every merge into the source's `main` that changes the app pushes a tag here, and the workflow of this repository builds that version of the private source for the four systems and publishes them together. The update bundle of each computer system is signed with the updater key; the app accepts updates from no other key.
