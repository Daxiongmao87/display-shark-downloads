# Display Shark

Turn an Android phone or tablet into an extra Linux monitor over Bluetooth Classic. Move a window onto the extra desktop and keep your keyboard and mouse on the computer. No Wi-Fi or USB connection is needed to stream.

**Closed test · 0.5.0** · The companion requires the Display Shark Android app. The Linux download alone cannot receive a display. This test build has no ads or purchases.

[Download for Ubuntu 24.04 x86-64](https://github.com/Daxiongmao87/display-shark-downloads/releases/download/v0.5.0/display-shark-linux-x86_64-r2.tar.gz) · [Privacy policy](https://daxiongmao87.github.io/display-shark-downloads/privacy.html)

If you downloaded the original Linux archive, replace it with revision 2. It addresses a crash when reconnecting.

## Choose your Android app

- **Android 7 and newer** — Use the Google Play closed test when available. The installer check requires Google Play.
- **Android 5 and 6 only** — [Download the signed legacy APK](https://github.com/Daxiongmao87/display-shark-downloads/releases/download/v0.5.0/Display-Shark-0.5.0-legacy.apk). This separate app receives updates manually. Its installation does not count toward Play testing. Installation and startup were checked in Android 5 and 6 emulators. Bluetooth streaming on those versions is untested.

To check the legacy APK on Linux before transferring it to Android, run the command below. Install only if it reports OK. If Android requires permission to install from outside Play, disable that permission again after installation.

```sh
echo 'e5f12efd486866b96cb952486954ad222be485a54ec0b638ae75f86af1476aa8  Display-Shark-0.5.0-legacy.apk' | sha256sum -c -
```

## Set up Linux

Use Ubuntu 24.04 with GNOME on Wayland, Python 3.12, PipeWire and Bluetooth Classic. Other desktops and releases are untested. Quit Display Shark before upgrading. From the download directory, verify the file, install dependencies and run the installer as your normal user.

```sh
echo '23c6460fcac03edba2ecbfefcf793b9e91b0982116737c92ed8beb30cf314c4d  display-shark-linux-x86_64-r2.tar.gz' | sha256sum -c -
sudo apt install bluez pipewire python3-gi python3-dbus python3-numpy python3-venv gir1.2-gtk-3.0 libayatana-appindicator3-1 gnome-control-center
tar -xzf display-shark-linux-x86_64-r2.tar.gz
cd display-shark
bash scripts/install
~/.local/bin/display-shark
```

Stop if the checksum fails. Installation may download PyAV 17.0.0 into a private virtual environment. Future launches are available in the desktop app menu.

## Connect

1. Pair the computer and Android device in Bluetooth settings. On Linux click **Refresh**, select the paired device and click **Apply**.
2. Open Display Shark on Android. Allow Nearby devices if asked and tap the paired computer. Video mode requires Android 6 or later with an AVC decoder. For Android 5 choose Desktop on Linux first.
3. Use **Arrange screens** on Linux, drag the new monitor into position and select **Remember positions**. Move a window to the new screen. Disconnecting can move windows back.
4. Tap the display for **Stream settings**. Try a 1536 × 900 desktop sent at 1024 × 600. Match the aspect ratios. Higher frame targets depend on radio conditions, hardware and how much changes on screen. Touch and audio forwarding are unavailable.
5. Under **Battery** or **External power**, choose automatic connection, brightness, frame limit and whether to stay awake. For background opening, connect once, use **Link computer for auto-start** and enable **Open when linked Bluetooth connects**. This requires companion device support and a Bluetooth connection event. Proximity alone does not start streaming.

## Feedback and removal

Email [Cosmic Bearcat](mailto:cosmicbearcat@gmail.com) with your Android version, hardware model, Linux version, stream mode and what happened. Omit Bluetooth addresses and private screen content.

To uninstall, disable login startup and quit the Linux app. Remove the display-shark launcher in ~/.local/bin, the display-shark directory in ~/.local/share, and dev.displayshark.Host.desktop in ~/.local/share/applications. Remove ~/.config/display-shark to erase saved settings. Custom XDG paths may differ. Uninstall the Android app separately.

© 2026 Cosmic Bearcat. Display Shark is proprietary. You may install and run this build for personal testing. Third-party software remains subject to its own licenses.
