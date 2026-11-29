---
title: Code[Lock] Support
---

# Code[Lock] Support

Code[Lock] asks for a password before chosen apps open on your Mac.

Questions, problems, or ideas: write to **[miguel.rio.tinto@gmail.com](mailto:miguel.rio.tinto@gmail.com)**. We usually reply within two working days.

## Getting started

1. Download `CodeLock-<version>.dmg` from [Releases](https://github.com/miguelriotinto/codelock-app/releases/latest).
2. Open the DMG and drag Code[Lock] to Applications.
3. Open Code[Lock] from Applications and follow the five setup steps.

## Setup

Setup takes five steps:

1. **Choose your password** — at least 4 characters, used to unlock apps.
2. **Save your recovery key** — a one-time key `XXXX-XXXX-XXXX-XXXX` that lets you reset the password if you forget it. Copy, print, or save it. Setup continues only after you tick "I saved my recovery key".
3. **Choose apps to lock** — System Settings is suggested (it's where Code[Lock]'s background item can be switched off).
4. **Turn off notification previews** for locked apps in System Settings > Notifications.
5. **Done** — Code[Lock] registers as a login item and starts guarding.

## Using Code[Lock]

- **To unlock an app:** when a locked app is opened, Code[Lock] shows a prompt. Enter the password and click Unlock.
- **To add or remove locked apps:** open Code[Lock] from the menu bar (you'll need the password). Click **+** to add apps or **−** to remove them.
- **Change password:** Code[Lock] > Settings > Password > Change Password…
- **New recovery key:** Code[Lock] > Settings > Password > New Recovery Key…
- **Pause:** in the menu bar menu, choose **Pause Until Next Login…**. This quits Code[Lock] until you log in again.

## Relocking

Locked apps relock automatically when:

- The screen locks
- The Mac sleeps
- You switch account (fast user switching)
- After the idle time you set in Settings > General > Relock when idle

## Troubleshooting

<details>
<summary><b>Forgot password?</b></summary>

The unlock prompt shows "Forgot password? Use Recovery Key…". Enter your recovery key, set a new password, and save the new recovery key. The old key stops working.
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

<details>
<summary><b>Can Code[Lock] be switched off?</b></summary>

Yes, in System Settings > General > Login Items. This is why setup suggests locking System Settings. If the background item is disabled, Code[Lock] shows a banner when it next runs.
</details>

[Privacy Policy](privacy.html)
