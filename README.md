# The Crewdeck app for Mac

Crewdeck is the company's own workplace for people and AI agents. This app is a window on your company's Crewdeck, like the Slack app; the company's address is entered once. Apple silicon and Intel Macs.

## Install

1. Open the latest release on the right and download `Crewdeck_<version>.dmg`.
2. Open the image and drag Crewdeck into Applications.
3. Open Crewdeck. macOS says it cannot verify the developer: close that, open System Settings → Privacy & Security, scroll down, press **Open Anyway** next to Crewdeck, and confirm. Once.
4. Enter the address of your company's Crewdeck, the one the owner gave you, and press Open.
5. Sign in as in the browser: your email and the code, or GitHub.

The app keeps you signed in, shows the unread count on its dock icon and updates itself from the releases here: a newer version is installed in the background, and the Company menu offers to restart when it is ready.

## Releases

A release is made by itself: every merge into the source's `main` that changes the app pushes a tag here, and the workflow of this repository builds that version of the private source and publishes it. The update bundle is signed with the updater key; the app accepts updates from no other key.
