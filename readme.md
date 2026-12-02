# LocalVPN — Standalone Releases

LocalVPN is an on-device firewall and DNS network inspector for Android. It lets you see which domains apps contact in the background and block unwanted endpoints directly on your phone, without external VPN servers or root access.

## What It Does

- **On-Device Filtering**: Uses Android's `VpnService` locally (`10.0.0.2`) to inspect and filter DNS queries in memory. Your traffic is never routed through third-party servers.
- **Live Activity & Per-App View**: View timestamped DNS requests in real time or grouped by installed app.
- **Custom Rules & Wildcards**: Block exact domains or entire subdomains (`*.example.com`), edit existing rules, and unblock domains or subdomains with one tap.
- **Import & Export**: Sync blocklists from a URL, import `.txt` or hosts files from your device, and export your rules as a backup.

## Download

Choose the APK that matches your device from [localvpn-app-release](https://github.com/Nikhil012N/localvpn-app-release):

| APK File | Download | Device Type | Notes |
| :--- | :--- | :--- | :--- |
| `localVpn-v8a.apk` | [Download](https://github.com/Nikhil012N/localvpn-app-release/raw/main/localVpn-v8a.apk) | Modern Android phones (64-bit ARM) | Recommended for most devices (Samsung, Pixel, Xiaomi, OnePlus, etc.). |
| `localVpn-universal.apk` | [Download](https://github.com/Nikhil012N/localvpn-app-release/raw/main/localVpn-universal.apk) | All devices (Universal) | Works on any Android phone, tablet, or emulator if you are unsure of your CPU. |
| `localVpn-v7a.apk` | [Download](https://github.com/Nikhil012N/localvpn-app-release/raw/main/localVpn-v7a.apk) | Older 32-bit ARM phones | For older budget devices. |
| `localVpn-x86_64.apk` | [Download](https://github.com/Nikhil012N/localvpn-app-release/raw/main/localVpn-x86_64.apk) | 64-bit PC emulators & ChromeOS | For Android Studio Emulator, BlueStacks, LDPlayer, or x86_64 Chromebooks. |
| `localVpn-x86.apk` | [Download](https://github.com/Nikhil012N/localvpn-app-release/raw/main/localVpn-x86.apk) | 32-bit PC emulators & tablets | For older 32-bit x86 emulators or Intel Atom tablets. |

## Installation

1. Download the APK matching your device from the table above.
2. Open the `.apk` file from your **Downloads** folder.
3. If prompted with *Install unknown apps*, enable **Allow from this source** in Settings.
4. Tap **Install**, open **LocalVPN**, and tap **Turn On Protection**.
5. Accept the standard Android VPN connection prompt to start local filtering.

## Release Info

- **Version**: `1.0.0`
- **Supported Android**: Android 8.0 (API 26) to Android 16 (API 36)
- **Developer**: Nikhil Kumar
