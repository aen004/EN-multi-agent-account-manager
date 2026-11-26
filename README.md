# MAAM (Multi-Agent Account Manager)

[![LINUX DO](https://img.shields.io/badge/Community-LINUX%20DO-0064e0?style=flat-square)](https://linux.do/)

A cross-platform (macOS / Windows / Android / iOS) multi-account isolation and fast-switching tool for AI assistants, built on Tauri 2. Once installed, the app is named **MAAM**.

MAAM is the English fork of the upstream project 叠号 (Multi-Agent Account Manager). For the original Chinese documentation, see [README.zh-CN.md](README.zh-CN.md).

## Supported Services & Key Features

| Service | Status | Description |
| --- | --- | --- |
| **Muse · Meta** | Enabled | Isolated sessions, email detection, detailed quota and extra-quota sync, Space preview |
| **Hark** | Enabled | Isolated sessions, email detection, daily/monthly dual-limit quota sync |
| **External API / CLI Agent** | Available in group chat (desktop) | Connect OpenAI-compatible APIs and local CLI tools to join mixed group chats |

- **Native-grade multi-account isolation**: macOS and iOS (iOS 17+) use isolated UUID `WKWebsiteDataStore` instances, Windows uses isolated WebView2 `UserDataFolder`s, and Android uses isolated WebView `MULTI_PROFILE`s.
- **Multi-account group chat collaboration (desktop)**:
  - Create, edit, and delete group chats with Muse, Hark, and external OpenAI-compatible API / local CLI Agent accounts collaborating in the same group.
  - Supports three collaboration modes — **parallel discussion**, **review flow**, and **A2A relay** — with `@member`, `@channel`, and `@all` mention routing; when auto-selecting an account by channel, it picks intelligently based on remaining quota and automatically cools down and switches on failure.
  - Advanced orchestration features: **shared context & Skills**, **member role settings**, **save round conclusions**, **new topics**, and **custom site-selector adapter overrides**.
- **End-to-end encrypted multi-device sync (all four platforms)**:
  - **LAN direct-transfer QR scan**: automatically filters out proxy TUN / virtual network adapters and detects the real physical LAN IP, using `AES-256-GCM` end-to-end encryption, and automatically closes after 3 minutes or 3 pulls; iOS / Android support native camera scanning for one-tap pull-and-merge, no manual copying required.
  - **Optional Cloudflare zero-knowledge encrypted relay channel (off by default)**: enable it manually when cross-network access or a proxy makes a direct LAN connection inconvenient (default relay `https://sync.ldjx7.qzz.io`, or self-host with [`relay-worker/`](relay-worker)); each transfer generates a fresh random one-time 256-bit key locally that only exists in the QR code / sync string, no user data is collected, the server only temporarily stores ciphertext it cannot decrypt, and destroys it after 3 minutes or once pulled.
  - **`.maam` encrypted backup files**: export and import account configs, proxies, timezones, group chats, and isolated-container Cookie login states; on-disk merging is append-only incremental, preserving existing local data.
- **Cookie import login & email detection (all platforms)**:
  - In the "Add Account" or "Account Settings" dialog, paste a **JSON array**, a Netscape **`cookies.txt`**, or an HTTP **`Cookie:` request header** to import the corresponding account's isolated container (supported on macOS / Windows / Android / iOS).
  - Importing at creation validates and writes the cookies before opening the page, so you land directly in a signed-in state.
  - Automatically extracts the real email from cookies, page data, and Meta Account Center (`accountscenter.meta.com`); if the imported cookies contain no `.meta.com` credentials and no email can be read, the account is marked as "Signed-in account" with a **"Email not retrieved · Rename manually"** shortcut button below it.
- **Same-proxy anti-rate-limit keep-alive & detection frequency (configurable on desktop)**:
  - In **Settings**, you can enable "Keep alive only the current account on a shared proxy" (on by default): accounts on the same platform without their own proxy, or sharing one proxy, keep only the currently active window alive, and switching accounts automatically releases the old window; turning it off restores full background warm-up keep-alive.
  - Custom "Background silent keep-alive / quota check interval" (default 15 minutes, supports `0–120` minutes; `0` means manual refresh only); when manually refreshing multiple accounts on separate proxies, requests are automatically staggered 1.2 seconds apart.
- **Automatic tool-permission approval (desktop)**:
  - After enabling "Auto-approve permission requests (foreground and background keep-alive accounts)" in **Settings** (bottom-left), the current page and background warmed-up keep-alive accounts automatically detect authorization cards/popups and prefer one-time approval buttons ("Allow once", "Allow", "Approve", etc.), while strictly blocking high-risk actions such as deletion, account cancellation, sign-out, payments, and password changes.
- **Login-state validation & abnormal-state recovery**:
  - Actively and passively detects whether login states are still valid, automatically clearing expired sessions when signed out; detects error or restricted pages, marks them red as "Abnormal status", and offers one-click **Clear and re-login**; group chats and auto account selection automatically skip abnormal accounts.
- **Quick account switching, tray, proxy & dark mode**:
  - Switch accounts with `⌘1~9` / `Ctrl+1~9` and `⌘↑`/`⌘↓`/`⌘[`/`⌘]`, a global show/hide hotkey, minimize-to-tray on close, and dark mode following the system.
  - Per-account independent HTTP CONNECT proxies (`http://host:port`, supported on macOS / Windows / iOS) with one-click speed tests, display of remaining auth-cookie validity, one-click copy of the current account's cookies, and in-client GitHub Releases `SHA-256`-verified update-over-install.

---

## Key Features in Detail

### 1. Multi-account group chat collaboration (desktop)

1. Click **"Group chats" → "+ Create group chat"** in the left sidebar, tick the multi-platform accounts to include, or click **"API/CLI"** to add external models / local command-line tools.
2. In the top toolbar you can configure **shared context & Skills**, edit member roles, **save round conclusions**, start a **new topic**, or configure **site adapters**.
3. Below the input box, choose **Parallel / Review flow / A2A relay** mode, type your message, and use `@member`, `@channel`, or `all members` to start a collaborative question.

### 2. Cookie import login (solving Google OAuth not working in embedded login)

1. **The difference between the two Cookie import methods (Muse · Meta)**:
   - **Importing only `muse.ai` cookies** (e.g. copying the `Cookie:` request header, or exporting only the `muse.ai` single-domain cookies): you can **sign in and use Muse chat, Spaces, and quota sync normally**; but since the `muse.ai` page itself does not return an email and `.meta.com` credentials are missing, the email **cannot be auto-detected** (clicking "Meta Account" in Muse settings will also show as signed out). The account will display as "Signed-in account"; you can fill in a remark name when adding it, or click **"Rename manually"** under the card to name it yourself.
   - **Importing `muse.ai` + `meta.com` cookies together (recommended)**: in addition to using Muse normally, the app will **automatically detect and update the real email from Meta Account Center (`accountscenter.meta.com`)**, and opening "Meta Account" will stay signed in.
2. **How to export multi-domain cookies**: we recommend the Chrome extension **Get cookies.txt LOCALLY** — click **Export All Cookies** (or click **Copy** in the top-right of the `muse.ai` and `accountscenter.meta.com` pages respectively and paste them together) to get a Netscape `cookies.txt` or JSON array, then paste it directly; the app automatically filters and only imports cookies for the currently supported service domains (`.muse.ai`, `.meta.com`, etc.), so no need to worry about cookies from other sites getting mixed in.
3. **Where to import**: click **"+ Add"** in the top-right of the service bar, paste into **"Import Cookie (optional)"**, then click **"Create and open"** to land directly in a signed-in state; or paste into **"Import Cookie"** under **"Account Settings (edit icon)"** on an existing account to overwrite and update it.

### 3. Encrypted multi-device sync (desktop ↔ iOS / Android)

1. **LAN direct-transfer QR scan (default)**:
   - On the sending device, click **"Sync" → "Start sharing"**; it skips the local proxy TUN / virtual adapters, automatically picks the real physical LAN IP, and generates a QR code containing a password (auto-closes after 3 minutes or 3 pulls).
   - On iOS / Android on the same LAN, tap **"Scan to sync directly"** to complete detection, pulling, decryption, and incremental merging; on desktop you can also paste a `maam-sync://...` sync string to pull directly.
2. **Official / Cloudflare encrypted relay channel (off by default, enable as needed)**:
   - When cross-network access or proxy restrictions block a direct LAN connection, manually tick **"Enable the official / Cloudflare encrypted relay channel"** on the sending device (built-in default channel `https://sync.ldjx7.qzz.io`, or enter your own self-hosted Worker address).
   - Each sync generates a fresh random one-time 256-bit key locally for `AES-256-GCM` end-to-end encryption; the key only exists in the `#` fragment of the QR code / sync string and is never uploaded to the server; the relay server collects no user data and cannot decrypt the ciphertext, and permanently destroys it when it expires (3 minutes) or the pull limit is reached.
   - To self-host the relay service, run `npx wrangler deploy` in the `relay-worker/` directory to deploy a Cloudflare Workers + Durable Objects instance.
3. **`.maam` encrypted backup files**:
   - Switch to the **"Encrypted backup file"** tab, set a password, and export/import a `.maam` encrypted package. Merging writes accounts, group chats, and external Agents incrementally and never deletes the receiving device's existing data.

### 4. Same-proxy keep-alive & frequency settings (desktop)

1. Click **"Settings"** in the bottom-left to configure **"Keep alive only the current account on a shared proxy (prevents rate limiting when multiple accounts share one IP)"** (on by default) and the **"Background silent keep-alive / quota check interval (minutes)"** (default 15 minutes, supports `5 / 15 / 30 / manual only (0)`).
2. When multiple Muse accounts share one proxy or all use the system default proxy, keeping the default on avoids triggering IP rate limits from concurrent requests across multiple instances; if each account already has its own separate egress proxy, you can turn the isolation switch off to restore full background warm-up.
3. On iOS / Android, only the current account session is ever open at a time and it closes when you go back — no background keep-alive or scheduled polling, so no extra configuration is needed.

---

## UI Preview

### Core features (desktop)

<p align="center">
  <img src="docs/screenshots/desktop-group-chat.png" alt="Multi-account group chat (A2A relay with external Agents)" width="32%" />
  <img src="docs/screenshots/desktop-cookie-import.png" alt="Add an account with direct Cookie import" width="32%" />
  <img src="docs/screenshots/desktop-auto-approve-settings.png" alt="Desktop settings and automatic tool-permission approval" width="32%" />
</p>

### macOS

<p align="center">
  <img src="docs/screenshots/macos-muse.png" alt="macOS Muse multi-account management and quota sync" width="49%" />
  <img src="docs/screenshots/macos-hark.png" alt="macOS Hark accounts with dual-limit quota" width="49%" />
</p>

### Windows

<p align="center">
  <img src="docs/screenshots/windows-muse.png" alt="Windows Muse multi-account management and quota sync" width="49%" />
  <img src="docs/screenshots/windows-hark.png" alt="Windows Hark accounts with dual-limit quota" width="49%" />
</p>

### Android

<p align="center">
  <img src="docs/screenshots/android-muse-accounts.png" alt="Android Muse multi-account and quota" width="210" />
  <img src="docs/screenshots/android-hark-accounts.png" alt="Android Hark accounts with dual-limit quota" width="210" />
  <img src="docs/screenshots/android-muse-chat.png" alt="Android isolated session interface" width="210" />
  <img src="docs/screenshots/android-update-modal.png" alt="Android in-app update check" width="210" />
</p>

---

## Download & Install

Download the installer for your platform from [GitHub Releases](https://github.com/ldjx7/multi-agent-account-manager/releases):

| Platform | Download file | Architecture / System requirements |
| --- | --- | --- |
| macOS | `account-manager-macos-universal.dmg` | Apple Silicon & Intel (macOS 14.0+) |
| Windows | `account-manager-windows-x64-setup.exe` | x64 (Windows 10 / 11) |
| Android | `account-manager-android-universal-release.apk` | Universal ABI (Android 7.0+) |
| iOS | `account-manager-ios-unsigned.ipa` | arm64 unsigned installer (iOS 17.0+, self-signing required) |

> `account-manager-macos-universal.app.tar.gz` is only for in-app auto-updates on macOS; for first-time installs, download the `.dmg`.

### macOS install notes

1. **Drag into the Applications folder**: after opening `account-manager-macos-universal.dmg`, be sure to drag `MAAM.app` into `/Applications` before launching. Do not run it directly from the mounted DMG image, or it will not be able to write/replace itself and in-app auto-update will instead open the extracted folder and prompt you to replace it manually.
2. **"“MAAM” is damaged and can't be opened" or "cannot verify the developer"**:
   - Because no paid Apple Developer certificate signing and notarization was purchased, macOS Gatekeeper attaches the `com.apple.quarantine` attribute to apps downloaded in a browser, triggering the "damaged" warning.
   - **Fix 1 (recommended, remove the quarantine attribute in Terminal)**:

     ```bash
     xattr -rd com.apple.quarantine /Applications/MAAM.app
     ```

     If you get a permissions error, use:

     ```bash
     sudo xattr -rd com.apple.quarantine /Applications/MAAM.app
     ```

   - **Fix 2 (allow in System Settings)**: click "Cancel" once, then open "System Settings → Privacy & Security", find the blocked-app notice at the bottom of the page, and click "Open Anyway".
   - If opening the `.dmg` itself also shows an error, first run `xattr -d com.apple.quarantine ~/Downloads/account-manager-macos-universal.dmg` on the `.dmg` in Terminal.
3. **Data retention**: account configs are stored in `~/Library/Application Support/com.ldjx.accountmanager/`, and web login states in the system `WKWebsiteDataStore`. Overwrite installs and in-app updates will not lose signed-in accounts.

### Windows install notes

1. **SmartScreen block ("Windows protected your PC")**:
   - Because the installer is not signed with a paid EV/OV code-signing certificate, Microsoft Defender SmartScreen may show a blocking window the first time you run `account-manager-windows-x64-setup.exe`.
   - Click **"More info"**, then **"Run anyway"** to install normally.
2. **Antivirus false positives & verification**:
   - If your antivirus flags the installer, check the official hash in `platforms.windows.sha256` in `latest.json` on the Release page and compare it with your local installer before allowing it:

     ```powershell
     Get-FileHash .\account-manager-windows-x64-setup.exe -Algorithm SHA256
     ```

3. **WebView2 runtime dependency**:
   - Requires the system Microsoft Edge WebView2 Runtime. Windows 11 includes it by default; on some stripped-down or older Windows 10 installs, if the app opens blank or fails to launch, go to the [Microsoft Edge WebView2 official download page](https://developer.microsoft.com/microsoft-edge/webview2/) and install the "Evergreen Standalone Installer (x64)".
4. **Install permissions & data retention**:
   - Installing to a system-protected directory requires UAC authorization. Account configs and each account's isolated WebView2 data directories are stored in `%APPDATA%\com.ldjx.accountmanager\`; overwrite installs and in-app updates will not clear existing login states.

### Android install notes

1. **Allow installing apps from unknown sources**: the first time you install the `.apk`, and when using in-app updates, the system will ask you to grant the "Allow installing apps from unknown sources" permission; go back after granting it and the system installer will launch to update-over-install.
2. **WebView kernel requirement**: multi-account isolation depends on the Android System WebView `MULTI_PROFILE` capability; if it reports as unsupported, update Android System WebView (or Chrome) from the app store or system updates.
3. **Consistent signing**: all Release APKs are signed with a fixed release key, so they can update-over-install directly while fully preserving multi-account login states.

### iOS install notes

1. **Self-signing**: `account-manager-ios-unsigned.ipa` is an unsigned build; use **Sideloadly / SideStore / AltStore** with your personal Apple ID to self-sign and install it on an iPhone (requires iOS 17.0+).
2. **Trust the certificate on first launch**: if you see "Untrusted Developer" when first opening the app, go to **"Settings → General → VPN & Device Management"** and trust the developer certificate (on iOS 16+, if prompted to enable Developer Mode, go to **"Settings → Privacy & Security → Developer Mode"**, enable it, and restart).
3. **7-day re-signing & data retention**: a free personal Apple ID signature is valid for 7 days; re-sign/renew in place with the same tool and account before expiry to keep local accounts and login states (SideStore also supports wireless renewal).
4. **Permissions**: when using the QR direct-transfer sync feature, grant "Camera" and "Local Network" permissions when the system prompts appear.

---

## In-App Updates & Releases

- **Check for updates in the client**: on desktop, click the "Update" button at the bottom of the left sidebar; on Android, tap the download icon in the top-right. You can check for the latest version and download, verify, and install it in one tap; the app also silently checks once at launch and shows a red-dot reminder.
- **Maintainers releasing a new version**:
  1. Update the app version in `package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, and `src-tauri/tauri.conf.json` in sync.
  2. Commit and push a `v*` tag (GitHub Actions will automatically build the four-platform installers (macOS / Windows / Android / iOS), generate `latest.json`, and create a Release):

     ```bash
     git tag v0.2.0
     git push origin v0.2.0
     ```

---

## Local Development

Requirements: Node.js 22+, Rust 1.85+; Android builds require the Android SDK and NDK 26+; iOS builds require Xcode on macOS.

```bash
npm ci
npm run tauri -- dev
npm run tauri -- build
bash scripts/build-ios-ipa.sh
cd relay-worker && npx wrangler deploy
```

---

## Community & License

This project is part of, and thanks, the [LINUX DO](https://linux.do/) open-source community.

This project is open source under the [Apache-2.0](LICENSE) license.
