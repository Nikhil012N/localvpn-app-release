# LocalVPN — Standalone Release & Download Guide

**LocalVPN** is an on-device personal firewall and network monitor for Android. It blocks hidden background trackers, analytics, and unwanted API endpoints directly on your phone — **without routing your internet traffic through external servers, without cloud tracking, and without requiring root access.**

---

## 🛡️ What Does LocalVPN Do?

Whenever apps on your phone connect to the internet, they send invisible domain lookups (called DNS requests) to load tracking scripts, analytics, and ads. 

**LocalVPN puts you in total control:**
1. **Blocks Hidden Trackers & Analytics**: Silently blocks data-harvesting endpoints in the background before they can contact your phone.
2. **100% Private (On-Device Loopback)**: Unlike commercial VPNs, LocalVPN runs an internal virtual firewall directly inside your device's memory (`10.0.0.2`). Your internet traffic never leaves your phone to an external VPN company.
3. **Inspect App Traffic in Real Time**: View exactly which domains each app is contacting, see live 12-hour timestamped logs, and block or unblock any API with a single tap.
4. **Custom Rules & Blocklist Feeds**: Import community blocklists or create your own custom domain and wildcard rules (`*.tracker.com`).
5. **Battery-Friendly & E-Ink Optimized**: Clean, distraction-free matte interface designed for minimal CPU usage, low battery impact, and crisp readability on both AMOLED and E-Ink displays.

---

## 📥 Which File Should I Download?

Find the APK matching your device type in the table below:

| APK File | Recommended For | Description |
| :--- | :--- | :--- |
| **`app-arm64-v8a-release.apk`** | **95% of Modern Android Phones** | **Most Popular.** For Samsung Galaxy, Google Pixel, Xiaomi, OnePlus, Motorola, Vivo, Oppo, Nothing, etc. (Android 8.0+). Smallest file size, best battery efficiency. |
| **`app-universal-release.apk`** | **All Devices (Universal Fallback)** | **Choose this if you don't know your phone's processor.** Contains code for all architectures. Works on any phone, tablet, or emulator. |
| **`app-armeabi-v7a-release.apk`** | **Older 32-bit Phones** | For older budget smartphones manufactured prior to 2017–2018. |
| **`app-x86_64-release.apk`** | **PC Emulators & ChromeOS** | For 64-bit Android on PC emulators (BlueStacks, LDPlayer, Android Studio emulator) and Intel/AMD Chromebooks. |
| **`app-x86-release.apk`** | **32-bit PC Emulators / Tablets** | For older 32-bit Intel Atom tablets or legacy PC emulators. |

---

## 📲 How to Install (Step-by-Step)

1. **Download the APK** matching your phone from the table above.
2. Open your phone's **Downloads** folder and tap the `.apk` file.
3. If Android prompts you with *"Install unknown apps"*, tap **Settings** and toggle **"Allow from this source"**.
4. Tap **Install**, then open **LocalVPN**.
5. Tap **"Turn On Protection"**. When Android shows the standard system prompt:
   > *"LocalVPN wants to set up a VPN connection that allows it to monitor network traffic..."*  
   Tap **OK**. (This is Android's required permission for local firewall loopbacks).

---

## ⚙️ How It Works (Under the Hood)

```
[ Your Apps ] ───▶ [ LocalVPN On-Device Engine ]
                          │
          ┌───────────────┴───────────────┐
          ▼                               ▼
    [ Tracker / Ad ]              [ Safe Traffic ]
     Rule Matched?                  Rule Matched?
          │                               │
       🚫 BLOCKED                       ✅ ALLOWED
  (Returned 0.0.0.0 locally)     (Forwarded to Secure DNS 1.1.1.1)
```

- When an app makes an outbound query, LocalVPN checks your blocklist in real time.
- If the domain matches a blocked tracker, it is instantly sinkholed (`0.0.0.0`).
- If the domain is clean, it passes directly through to your Wi-Fi or mobile data without delay.
- Everything is logged locally in your phone's private storage so you can review it in the **Activity** tab anytime.

---

## 📋 App Release Version

- **Current Version**: `v0.0.1`
- **Target OS**: Android 8.0 (Oreo / API 26) through Android 15/16 (API 36)
- **Permissions Required**:
  - `VpnService`: Required by Android to create a local firewall loopback.
  - `Internet`: Used strictly by Google AdMob and custom blocklist URL imports.
  - `Query All Packages`: Enables identifying and displaying app icons in your traffic logs.

---

## 🔒 Privacy Guarantee

- **No Remote VPN Servers**: LocalVPN does not route or tunnel your traffic through third-party servers.
- **No Personal Data Harvesting**: Your browsing history and network queries are never uploaded or sold.
- **Open & Transparent**: Logs remain on your physical hardware in a local SQLite database that you can clear or export at any time.
