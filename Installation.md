# Installation

Radboard is distributed as an APK file and is not available on the Google Play Store. You will need to install it manually using one of the methods below.

---

## Requirements

- Android 11 or above
- Landscape orientation support
- ~30MB free storage

---

## Method 1 — Download from GitHub (Recommended)

1. Go to the [latest release](https://github.com/RADCOLOUR/Radboard/releases/latest) on GitHub
2. Under **Assets** tap or click the `.apk` file to download it
3. Once downloaded, open the file on your device
4. If prompted by Google Play Protect, tap **Install Anyway**
5. If prompted to allow installs from unknown sources, tap **Settings**, enable it, then go back and tap **Install**. This is required for the Auto Updates.

---

## Method 2 — ADB Install (Advanced)

If you are installing from a computer:

1. Enable **Developer Options** on your device — go to **Settings → About → Build Number** and tap it 7 times
2. Enable **USB Debugging** in Developer Options
3. Connect your device to your computer via USB
4. Open Terminal and install the APK via ADB.

## Google Play Protect Warning

Because Radboard is not distributed through the Play Store, Google Play Protect may display a warning when installing. This is expected for all sideloaded apps and does not mean the app is harmful.

To proceed:
- Tap **Install Anyway** on the Play Protect warning screen, or
- Temporarily disable Play Protect in **Play Store → Menu → Play Protect → Settings**

If you are concerned, the full source code is available on [GitHub](https://github.com/RADCOLOUR/Radboard) for review.

---

## Updating

Radboard checks for updates automatically on every launch. When an update is available you will be prompted to download and install it directly from within the app.

To update manually, download the latest APK from the [releases page](https://github.com/RADCOLOUR/Radboard/releases) and install it over the existing version. You do not need to uninstall first as long as the APK is signed with the same key (it should be).

---

## Uninstalling
Go to **Settings → Apps → Radboard → Uninstall**.

If the app is set as a home launcher it may be protected from uninstall. In that case use ADB:
```bash
adb shell pm uninstall com.radcolour.myapplication
```

---

