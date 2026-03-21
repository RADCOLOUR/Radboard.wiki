# Settings

The Settings screen is accessible from the sidebar on the main screen. It lets you configure update preferences, manage imported data, and view app information.

---

## Opening Settings

1. Swipe from the left edge of the screen or tap the **menu icon** in the top left
2. Tap **Settings** at the bottom of the sidebar

---

## Updates

### Pre-release Updates

| State | Behaviour |
|---|---|
| Off (default) | Radboard only checks for stable releases |
| On | Radboard checks for pre-release builds as well as stable releases |

When pre-release updates are enabled, Radboard will offer to install a pre-release build if it is newer than both the currently installed version and the latest stable release. If the latest stable release is newer than the latest pre-release, the stable release is offered instead.

Pre-release builds may contain new features that are still being tested. They are recommended for users who want early access to new functionality and are comfortable with the possibility of bugs.

To enable pre-release updates:
1. Open **Settings**
2. Toggle **Pre-release updates** on

---

## Data

### Clear Imported Chords

Removes all chords that have been imported from `.radguitar`, `.radbass` or `.radpack` files.

- Built-in chords are not affected
- This action cannot be undone
- The chord browser will revert to showing only the built-in library after clearing

To clear imported chords:
1. Open **Settings**
2. Tap **Clear** next to **Clear imported chords**
3. Confirm by tapping **Clear** in the confirmation dialog

---

## About

### Version

Displays the currently installed version of Radboard.

- Tap the version card to copy the version number to the clipboard
- This is useful when reporting bugs or checking if you are up to date

### Checking for Updates Manually

Radboard checks for updates automatically on every launch. There is no manual check button, just simply close and reopen the app to trigger a fresh update check.

---

## Update Behaviour

Every time Radboard launches it follows this sequence:

1. Loads the built-in chord library
2. Checks for any previously downloaded update APK and offers to install it if found
3. Checks for an internet connection
4. If online, queries the GitHub releases API for the latest version
5. If a newer version is found, shows an update dialog with release notes
6. If the user confirms, downloads the APK and installs it directly

If there is no internet connection, Radboard shows a warning and offers two options:
- **Retry** — checks the connection again
- **Continue Anyway** — skips the update check and loads the app normally

All core features work fully offline. The internet connection is only used for update checking and font loading.

---
