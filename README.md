# VolumeLock

Keep each Windows app at the volume you choose. VolumeLock runs in the notification area and remembers your mixer levels, even when apps restart or create new audio sessions.

**[3.3.0 beta](https://github.com/Storm4105/VolumeLock/releases/tag/v3.3.0) · Windows 10 and 11 · x64**

> [!WARNING]
> This beta is unsigned. Windows may display an unknown-publisher or SmartScreen warning. Only use files from this repository and verify the [SHA-256 checksums](downloads/SHA256SUMS.txt). Keep your security protections enabled.

| Download | Getting started |
| --- | --- |
| [Windows installer](https://github.com/Storm4105/VolumeLock/releases/download/v3.3.0/VolumeLockSetup-3.3.exe) | Run setup and choose whether to start with Windows and create a desktop shortcut. Installs for the current user. |
| [Portable ZIP](https://github.com/Storm4105/VolumeLock/releases/download/v3.3.0/VolumeLock-3.3-portable.zip) | Extract the ZIP and open **VolumeLock.exe**. No installer required. |

## What changed in 3.3

Volume enforcement runs on its own thread, so opening a dialog or redrawing the mixer doesn't hold up audio corrections. VolumeLock applies reductions before loading icons or saving settings. It also recognizes common versioned install folders and build filenames, which helps keep rules across app updates.

**Choose which profile wins.** Open **Settings → Profiles**, select a rule and use **Up** or **Down**. Click **Save**. If several matching apps are running, VolumeLock uses the first rule on the list. When they close, it returns to your manual profile.

![Profile priorities with example rules for games, music and streaming](images/profile-priorities.png)

## Set your mix

1. Play audio in an app, then click the VolumeLock tray icon.
2. Drag the slider or click the percentage to type an exact level. Click the speaker to mute without losing your setting.
3. Choose how much control to give Windows. You can change this at any time.

| Mode | What happens with a saved level of 20% |
| --- | --- |
| **Locked** | VolumeLock returns the app to 20% if it gets louder or quieter. |
| **Volume ceiling** | The app can drop to 5%. If it jumps to 30%, VolumeLock brings it back to 20%. Enable this in the three-dot menu. |
| **Unlocked** | Windows and the app control the mixer. Your saved settings stay available. |

![VolumeLock mixer with favorites, mute controls and a volume ceiling](images/mixer.png)

## Everyday controls

- **Quick mixer** — Middle-click the tray icon for active apps only. Right-click it to change profiles or pause all locks for 15 minutes.
- **Profiles** — Start with Normal, Gaming, Music or Streaming. Create your own mix and switch automatically when a specific program runs.
- **Outputs** — Use shared defaults or save separate levels for speakers and headphones.
- **Groups** — Link volume and mute edits across related apps. Pin favorites, choose a custom icon or give an app a more readable name.
- **Shortcuts** — Press Ctrl+L for keyboard controls or Ctrl+Z to undo. Enable customizable global shortcuts in Settings.
- **Backups** — Export your settings or restore one of five automatic snapshots under Settings → Backup.

![Quick mixer showing three active apps](images/quick-mixer.png)

*Screenshots use example settings.*

## More controls

- **Forgotten apps** stay hidden and under Windows control across restarts. Restore one from the tray menu or **Settings → General → Forgotten apps** to recover its saved rules.
- **Microphone lock** is optional. Choose an input and percentage under **Settings → Audio**. VolumeLock adjusts the input level without recording audio or changing the microphone mute switch.
- **Fades** smooth intentional profile and mute changes. Choose a duration in **Settings → Audio**.
- **Favorites** can be reordered by dragging a star or app name. Use **Manage profiles** in the profile menu to duplicate or rename a mix.

## What to expect in the beta

VolumeLock controls Windows playback sessions. Independent in-app sliders and playback device master volume are separate. A session can briefly play at its original level before correction. A ceiling is not a hard audio limiter.

Closing the window keeps locks active. Choose **Exit** from the tray menu to stop VolumeLock. To uninstall the installed edition, use Windows Settings → Apps. Saved preferences remain in `%LOCALAPPDATA%\VolumeLock`. The portable edition uses the same settings folder.

Settings and diagnostics are stored locally. Manual checks and optional daily notifications read the public version file from GitHub by default. Updates are never installed automatically. Backups can contain local file paths. Keep them private.

## Feedback

[Report a bug](https://github.com/Storm4105/VolumeLock/issues/new) with your Windows version, audio device, steps to reproduce and what happened. Remove private details from screenshots.

This repository distributes the Windows builds and documentation. The application source code is private.
