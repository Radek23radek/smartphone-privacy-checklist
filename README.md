# 📱 Smartphone Privacy & OPSEC Checklist (2026)

[![Official Website](https://img.shields.io/badge/Website-radoslawzwolan.com-0ea5e9?style=flat-square)](https://radoslawzwolan.com/)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20PL%20%7C%20NL%20%7C%20ES-1e293b?style=flat-square)](#-available-in-4-languages)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)

> **A practical, no-fearmongering smartphone privacy, de-Googling, GrapheneOS & mobile OPSEC checklist — updated for 2026.**  
> Maintained by **[Radosław Zwolan](https://radoslawzwolan.com/about-us)**, author of *[Is Your Phone Spying on You? How Big Tech and Governments Track Every Move You Make](https://radoslawzwolan.com/b/6wd5E)*.

---

## 🌐 Available in 4 Languages

- 🇬🇧 **English:** You are reading it below ([Blog EN](https://radoslawzwolan.com/blog/blog-en) • [English Edition EPUB](https://radoslawzwolan.com/b/6wd5E))
- 🇵🇱 **Polski:** [Checklista prywatności telefonu (PL)](docs/checklist-pl.md) ([Blog PL](https://radoslawzwolan.com/blog/blog-pl) • [Wydanie Polskie EPUB](https://radoslawzwolan.com/b/PNwjB))
- 🇳🇱 **Nederlands:** [Smartphone Privacy Checklist (NL)](docs/checklist-nl.md) ([Blog NL](https://radoslawzwolan.com/blog/blog-nl) • [Nederlandse Editie EPUB](https://radoslawzwolan.com/b/MLfWs))
- 🇪🇸 **Español:** [Lista de Privacidad Móvil (ES)](docs/checklist-es.md) ([Blog ES](https://radoslawzwolan.com/blog/blog-es) • [Edición en Español EPUB](https://radoslawzwolan.com/b/6ChIN))

---

## 🔍 1. Audit What Your Phone Is Doing Right Now (5 Minutes)

- [ ] **Uninstall unused apps first** — every dormant app retains ad SDKs, permissions, and background wakeups. *An app that isn't installed cannot send data.*
- [ ] **Android:** Open `Settings → Security & privacy → Privacy → Privacy Dashboard` and inspect which apps accessed **Location**, **Camera**, and **Microphone** over the past 24h–7d.
- [ ] **iPhone:** Enable `Settings → Privacy & Security → App Privacy Report` to see sensor access and external tracking domains contacted in the background.
- [ ] **iPhone:** Run `Settings → Privacy & Security → Safety Check` to verify who has shared access to your location and Apple Account.

📖 *Full walkthrough:* [How to Check If Your Phone Is Spying on You — and Stop Background Tracking (2026 Guide)](https://radoslawzwolan.com/blog/blog-en/how-to-check-if-your-phone-is-spying-on-you-stop-background-tracking)

---

## 🤖 2. Standard Android Hardening (15 Minutes)

- [ ] **Permission Manager:** Set *Location* from `Always` to `Only while using` or `Don't allow`. Disable **Use precise location** for weather, news, and shopping apps.
- [ ] **Delete Advertising ID (AAID):** `Settings → Privacy → Ads → Delete advertising ID` (zeros out cross-app ad tracking tokens).
- [ ] **Disable Hidden Radio Scanning:** `Settings → Location → Location services` → turn OFF **Wi-Fi scanning** and **Bluetooth scanning** (otherwise Android scans even when Wi-Fi/Bluetooth are off).
- [ ] **Private DNS:** `Settings → Network & internet → Private DNS` → set `dns.quad9.net` (or another audited encrypted DNS resolver).
- [ ] **Disable Legacy 2G:** `Settings → Network & internet → SIMs → Allow 2G` → **OFF** (hardens against fake cell towers / IMSI-catchers on Android 12+).
- [ ] **Google Account & AI Activity:** Review `myactivity.google.com`, disable Google Maps **Timeline**, and disable or auto-delete **Gemini Apps Activity** (`Keep Activity`).

---

## 🍎 3. iPhone (iOS) Hardening (15 Minutes)

- [ ] **Block Cross-App Tracking:** `Settings → Privacy & Security → Tracking` → disable **Allow Apps to Request to Track**.
- [ ] **Clear & Disable Significant Locations:** `Location Services → System Services → Significant Locations` → Clear History & turn OFF.
- [ ] **Disable Apple Ads & Analytics:** Turn OFF **Personalized Ads** (`Apple Advertising`) and all toggles under `Analytics & Improvements` (including *Improve Siri & Dictation*).
- [ ] **Stolen Device Protection:** Enable under `Face ID & Passcode → Stolen Device Protection`.
- [ ] **iCloud Advanced Data Protection:** Enable end-to-end encryption for iCloud backups and photos (where available under local regulations).
- [ ] **High-Risk Users:** Consider **Lockdown Mode** (`Privacy & Security → Lockdown Mode`) if you may be targeted by commercial spyware.

---

## 🛡️ 4. GrapheneOS Quick-Start Checklist (Late 2026)

- [ ] **Check Official Supported Hardware:** Verify `grapheneos.org/faq#supported-devices` before buying.
  - Recommended as of late 2026: **Pixel 8 / 8a, Pixel 9 / 9a, Pixel 10 / 10a / 10 Pro** (7-year support, Verified Boot + Titan M2 + hardware MTE).
  - Avoid carrier-locked US Pixels (bootloader cannot be unlocked) and double-check Pixel 11 MTE firmware status before purchasing.
- [ ] **Install via Official Web Installer:** Re-lock the bootloader after flashing to enable full Verified Boot integrity checks.
- [ ] **Separate Profiles:** Keep your Owner profile Google-free; create a dedicated secondary profile (e.g., `Banking`) if you need **Sandboxed Google Play** for banking or work apps.
- [ ] **Per-App Hygiene:** Immediately after installing any app, open its Permissions and revoke **Network** (for offline apps), **Sensors** (accelerometer/gyroscope), and unnecessary files/contacts using **Storage Scopes** and **Contact Scopes**.
- [ ] **Check Banking Compatibility:** Consult the community-maintained list on `PrivSec.dev`; keep **Vanadium** as a web-banking fallback.

📖 *Deep dive:* [Is GrapheneOS Worth It in 2026? Hardware, Sandboxed Google Play & Banking Apps Explained](https://radoslawzwolan.com/blog/blog-en/is-grapheneos-worth-it-2026-banking-apps-hardware-guide)

---

## 🧰 5. Recommended Privacy-First App Stack

| Category | Recommended Open / Privacy-Focused Tools |
|---|---|
| **Messaging** | Signal, Molly (hardened Signal fork), SimpleX Chat, Briar |
| **Browser** | Vanadium (GrapheneOS), Brave, Firefox (hardened), Tor Browser |
| **Passwords & 2FA** | Bitwarden, Proton Pass, KeePassDX (offline), Aegis Authenticator |
| **Offline Maps** | Organic Maps, OsmAnd |
| **Email** | Proton Mail, Thunderbird (formerly K-9 Mail) |
| **Encrypted DNS / VPN** | Quad9 (`dns.quad9.net`), Mullvad VPN, Orbot |
| **App Sources (GrapheneOS)** | Accrescent, Obtainium, F-Droid, official vendor APKs |

---

## 📚 Full Handbook (41 Documented Scenarios & GrapheneOS A–Z)

This repository is a concise open companion to the handbook **[Is Your Phone Spying on You? How Big Tech and Governments Track Every Move You Make](https://radoslawzwolan.com/b/6wd5E)** by **Radosław Zwolan** (DRM-free EPUB, updated November 2026, ISBN `978-83-984806-0-4`):

- **41 documented mobile surveillance scenarios** with verifiable sources
- **Complete Android & iPhone hardening** + **GrapheneOS A–Z** (installation, sandboxed Google Play, banking, profiles, Seedvault backups, Passkeys)
- **Deep OPSEC in practice:** offline GPS, home routers & DNS, SIM/IMSI-catchers & baseband isolation, sensor tracking without mic/GPS, and EXIF metadata stripping

👉 **[Browse All 4 Editions (EN • PL • NL • ES) at radoslawzwolan.com](https://radoslawzwolan.com/collection/all)**

---

## 🤝 Contributing

Spot an outdated menu path on Android 16 or iOS 26, or want to suggest an open-source tool? Feel free to open an Issue or Pull Request!
