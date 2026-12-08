# inOS: Be what?

**inOS: Be what?** is a lightweight, fast custom Android ROM project built for phones and tablets. Designed to breathe new life into classic and modern devices alike, **inOS** comes ready out of the box with Google Play Services, Lawnchair Launcher, custom boot animations, and bespoke system visuals—no separate GApps flash required.

---

## ✨ Key Features

- **Ready Out of the Box:** Pre-integrated Google Play Store, Google Play Services, and Google Setup Wizard (OpenGApps Pico).
- **Custom Home Experience:** Pre-installed Lawnchair Launcher as the default system home screen.
- **Bespoke inOS Visuals:** Custom **inOS** boot animation, custom default wallpapers, and branded system identity.
- **Lightweight & Smooth:** Optimized for responsive everyday performance on tablets and smartphones.

---

## 📱 Supported Devices

| Device Name | Codename | Model(s) | Current Version | Android Base | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Samsung Galaxy Note 10.1 (2014 Edition) Wi-Fi** | `n1awifi` | `SM-P600` | **inOS 1.0: Be what?** | Android 10 (Go-inspired) | ✅ Official |

> *More phones and tablets will be added to this list as new builds are released. Check the [Releases](../../releases) tab for the latest downloads.*

---

## 🚀 Installation Guide (TWRP Clean Flash)

> **Warning:** Always back up your important data and EFS partition in TWRP before flashing any custom ROM.

1. **Install TWRP Custom Recovery:** Make sure **TWRP** is already installed on your device (you can search Google for `"TWRP [your device model]"` to find the right recovery and installation guide for your phone or tablet).
2. Download the latest **inOS** `.zip` build for your device codename from the [**Releases**](../../releases) page.
3. Transfer the `.zip` file to your device's internal storage or microSD card.
4. Boot into **TWRP Custom Recovery**.
5. Go to **Wipe > Advanced Wipe** and select:
   - **Dalvik / ART Cache**
   - **System**
   - **Data**
   - **Cache**
6. Swipe to wipe, then return to the TWRP main menu.
7. Tap **Install**, select the **inOS** `.zip` file, and swipe to confirm flash.
8. Tap **Reboot System** (first boot may take a few minutes).

---

## 📝 Known Issues (v1.0)

- **Lawnchair First-Launch Notice:** On first boot, Lawnchair displays a one-time signature notice—simply tap **Done** to dismiss it permanently.

---

## 🙏 Credits & Acknowledgments

- **LineageOS Team & Device Maintainers** for the underlying device trees, kernels, and vendor blobs.
- **OpenGApps Project** for the integrated Google Apps packages.
- **Lawnchair Team** for the Lawnchair Launcher.
