<p align="center">
  <img src="assets/readme/icon.png" width="128" alt="Code[Lock] app icon">
</p>

<h1 align="center">Code[Lock]</h1>

<p align="center">
  <b>Lock apps. Keep the password.</b><br>
  Ask for a password before chosen apps open on your Mac.
</p>

<p align="center">
  <a href="https://github.com/miguelriotinto/codelock-app/releases/latest"><img src="https://img.shields.io/badge/Download_for_Mac-notarized_DMG-black?style=for-the-badge&logo=apple" height="40" alt="Download for Mac"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-26%2B-black" alt="macOS 26 or later">
  <img src="https://img.shields.io/badge/network-none-green" alt="No network access">
  <img src="https://img.shields.io/badge/data%20collected-none-green" alt="No data collected">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.png">
    <img src="assets/readme/hero-light.png" width="860" alt="Code[Lock] on the Mac: locked apps list with Mail, Photos, and System Settings">
  </picture>
</p>

---

Code[Lock] is a lightweight Mac app that asks for a password before chosen apps open. It exists so the owner of a **shared Mac** can keep **non-technical people** (family, kids, guests, colleagues) out of specific apps such as Mail, Photos, Messages, a banking app, or System Settings.

One password unlocks several apps at once. Locked apps relock when the screen locks, the Mac sleeps, or after an idle time you choose. Code[Lock] starts at login and comes back if it's quit.

## What it does

- **Lock any app** including built-in ones (Mail, Photos, Messages, System Settings, App Store, Terminal).
- **A locked app never shows content before you enter the password.** It's frozen before its window appears.
- **One password, several apps.** Set the password during setup. It unlocks all locked apps.
- **Recovery key** in case you forget the password.
- **Relocks automatically** when the screen locks, the Mac sleeps, or after an idle time you set.
- **Keeps running.** Starts at login and restarts itself if killed.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/prompt-dark.png">
    <img src="assets/readme/prompt-light.png" width="560" alt="Code[Lock] unlock prompt: Mail is locked, enter the password">
  </picture>
</p>

## What it doesn't protect against

Code[Lock] protects against **non-technical people** using your Mac. It **does not** protect against:

- **Terminal or Activity Monitor.** A technical user can use these to bypass locks.
- **Mac administrators** who can remove Code[Lock] or change system files.
- **Switching off Code[Lock]** in System Settings > General > Login Items. Hence the setup suggestion to lock System Settings.
- **Notification previews** for locked apps. Turn these off in System Settings > Notifications for each locked app.
- **A locked app reopened at login** before Code[Lock] starts. When you log out, untick "Reopen windows when logging back in".

Each macOS account sets up its own locks. Locks on one account don't affect another.

## Install

**[Download the latest version](https://github.com/miguelriotinto/codelock-app/releases/latest)** — `CodeLock-<version>.dmg` under *Assets*.

Drag Code[Lock] onto Applications and open it from there. It's signed with Developer ID and notarized by Apple. Requires macOS 26 or later on Apple silicon or Intel.

## Setup

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/setup-dark.png">
    <img src="assets/readme/setup-light.png" width="720" alt="Code[Lock] setup: choose apps to lock, with System Settings suggested">
  </picture>
</p>

Setup takes five steps:

1. **Choose your password** — at least 4 characters, used to unlock apps.
2. **Save your recovery key** — a one-time key `XXXX-XXXX-XXXX-XXXX` that lets you reset the password if you forget it. Copy, print, or save it. Setup continues only after you tick "I saved my recovery key".
3. **Choose apps to lock** — System Settings is suggested (it's where Code[Lock]'s background item can be switched off).
4. **Turn off notification previews** for locked apps in System Settings > Notifications, so previews don't appear before unlock.
5. **Done** — Code[Lock] registers as a login item and starts guarding.

## Privacy

Code[Lock] makes no network connections and collects nothing.

- **Password and recovery key** are stored only as salted hashes in your Mac's Keychain (service `com.singular.codelock`).
- **The list of locked apps** is stored in `~/Library/Application Support/CodeLock/`.
- No accounts, no analytics, no ads, no tracking, no data sent anywhere.

Read the full [Privacy Policy](https://miguelriotinto.github.io/codelock-app/privacy.html).

## Questions

<details>
<summary><b>Forgot password?</b></summary>

The unlock prompt shows "Forgot password? Use Recovery Key…". Enter your recovery key (the `XXXX-XXXX-XXXX-XXXX` from setup), set a new password, and save the new recovery key. The old key stops working.
</details>

<details>
<summary><b>Lost both password and recovery key?</b></summary>

You'll need to start over. This needs technical steps on purpose:

1. In Terminal: `launchctl bootout gui/$(id -u)/com.singular.codelock.agent`
2. Delete `~/Library/Application Support/CodeLock`
3. Run `defaults delete com.singular.codelock`
4. Open Keychain Access and delete the "com.singular.codelock" items
5. Open Code[Lock] again to start fresh setup
</details>

<details>
<summary><b>How do I uninstall Code[Lock]?</b></summary>

1. In Code[Lock]'s menu bar menu, choose **Pause Until Next Login…** (this quits Code[Lock]).
2. Drag Code[Lock] from Applications to the Bin.
3. Remove it from System Settings > General > Login Items if it's still listed.
</details>

<details>
<summary><b>Does it work with Touch ID?</b></summary>

No, on purpose. On a shared account, anyone with an enrolled finger could unlock your apps.
</details>

## Support

Questions, problems, or ideas? Write to **[miguel.rio.tinto@gmail.com](mailto:miguel.rio.tinto@gmail.com)**, or see the [Support page](https://miguelriotinto.github.io/codelock-app/). Release notes are in [Releases](https://github.com/miguelriotinto/codelock-app/releases).

---

<p align="center">
  <sub>Part of the Code[] family:
  <a href="https://github.com/miguelriotinto/codewhisper-app">Code[Whisper]</a> ·
  <a href="https://github.com/miguelriotinto/CodeRelay">Code[Relay]</a> ·
  <a href="https://github.com/miguelriotinto/homebrew-codeproxy">Code[Proxy]</a> ·
  <a href="https://github.com/miguelriotinto/codemark-app">Code[Mark]</a> ·
  <a href="https://github.com/miguelriotinto/codelock-app">Code[Lock]</a> ·
  <a href="https://github.com/miguelriotinto/codegrid-app">Code[Grid]</a> ·
  <a href="https://github.com/miguelriotinto/codedock-app">Code[Dock]</a></sub>
</p>
