# Installing and Re-signing the iOS App Yourself

[简体中文](ios-self-signing.zh.md)

DSH Remote's iOS client is distributed as an **unsigned IPA** and is not on the App Store. Using [SideStore](https://sidestore.io/) as the example, this guide explains how to install it on your own iPhone or iPad and how to **re-sign it from the phone alone** afterward.

> The initial setup needs a computer (USB + iloader). Once SideStore is installed, installing, updating, and re-signing all happen on the device. You can still use the [TestFlight beta](https://github.com/liguobao/ds-harness-remote/issues/20) instead if you prefer not to self-sign.

## What you need

- An iPhone or iPad running **iOS/iPadOS 16.4 or later**, with a passcode set.
- An **Apple ID** you can sign in with (a free account is enough; two-factor authentication is supported). A paid Apple Developer account is not required; it removes the 3-app limit and extends the signing period from 7 to 365 days.
- A working **Wi-Fi** connection. SideStore also needs [LocalDevVPN](https://apps.apple.com/app/localdevvpn/id6755608044) connected while installing, updating, or refreshing apps.
- **For the first setup only**: a computer (Windows, macOS, or Linux), a USB cable, and [iloader](https://iloader.app). On Windows, install iTunes first; on Linux, install usbmuxd.
- An unsigned IPA downloaded from this repository (see the next section).

A few free Apple ID limits are worth knowing up front:

- At most **3** self-signed apps can be installed at once, including SideStore itself.
- At most **10 new App IDs** can be created every 7 days. Renewals and updates reuse the existing App IDs.
- DSH Remote includes a Live Activity extension (a WidgetKit `.appex`) that takes an additional App ID. Signing tools re-sign both the app and the extension.

## 1. Download the unsigned IPA

Download the latest `dsh-remote-ios-<tag>-unsigned.ipa` from [GitHub Releases](https://github.com/flytutu-susu/ds-harness-remote/releases/latest).

- On the phone, open the release page and tap the IPA asset; it is saved to the Files app under Downloads. If you download on a computer, send it to the phone with AirDrop or through iCloud Drive.
- There is no need to unzip the IPA; SideStore can pick the `.ipa` file directly.
- If the latest release does not include an IPA yet, open [Actions → iOS unsigned IPA](https://github.com/flytutu-susu/ds-harness-remote/actions/workflows/ios-unsigned-ipa.yml) and download the `ios-unsigned-ipa-<sha>` artifact from a recent successful run (kept for 14 days; a GitHub sign-in is required). The archive contains the `dsh-remote-ios-<version>-<build>-unsigned.ipa` to install.
- Use only files from this repository's Releases or Actions. IPA files redistributed by third parties may have been repackaged.

## 2. First-time setup: install SideStore and DSH Remote

### 2.1 Install and connect LocalDevVPN

Install [LocalDevVPN](https://apps.apple.com/app/localdevvpn/id6755608044) from the App Store. Open it and tap **Connect**. The first time, iOS asks to add a VPN configuration; allow it and enter your passcode.

SideStore uses this on-device VPN to talk to its local services. **Before every install, update, or refresh in SideStore, make sure LocalDevVPN is connected and Wi-Fi is available.**

### 2.2 Install SideStore from a computer

These steps are needed only once (and again if SideStore itself has expired and can no longer open):

1. Download and install [iloader](https://iloader.app) on the computer.
2. Connect the iPhone to the computer with the USB cable; tap **Trust This Computer** on the phone and enter the passcode.
3. Open iloader, sign in with your Apple ID (it does not have to be your iCloud account, but use the same one on the phone later), select the device (click **Refresh Devices** if it is not listed), and click **SideStore (Stable)** under **Installers**.
4. On the phone, open **Settings → General → VPN & Device Management → Developer App**, select the entry named after your Apple account, tap **Trust "[account name]"**, then **Allow & Restart**, and enter the passcode.
5. Open **Settings → Privacy & Security → Developer Mode**, turn it on, and restart as prompted.
6. Open LocalDevVPN and tap **Connect**. Then open SideStore and sign in with the same Apple ID.
7. In SideStore's **My Apps**, tap the **7 DAYS** counter on the SideStore row to refresh it once and finish the setup. If prompted to revoke or create a signing certificate, choose **Yes** or **Refresh Now**.

SideStore returns to the home screen when done. If iloader or the on-device trust step fails, see SideStore's official [Prerequisites](https://docs.sidestore.io/docs/installation/prerequisites) and [Installation](https://docs.sidestore.io/docs/installation/install). For iloader itself, open an issue in [iloader's GitHub repository](https://github.com/nab138/iloader/issues).

### 2.3 Install DSH Remote through SideStore

Make sure the IPA is in the Files app, Wi-Fi is connected, and LocalDevVPN is connected:

1. Open SideStore, go to **My Apps**, and tap **+** in the top-left corner.
2. In the **Install App** dialog, choose **Choose from Files** and select the downloaded `.ipa`.
3. Wait for signing and installation to finish. Keep SideStore in the foreground and do not switch networks. If an Apple ID verification prompt or a revoke/create-certificate prompt appears, follow it.
4. Return to the home screen and open the new **DSH Remote** app. If it reports an untrusted developer on first launch, go to **Settings → General → VPN & Device Management**, trust the developer certificate, and try again.
5. Sign in with the same account you use on the Host to connect.

## 3. Re-signing later: from the phone only

A development certificate from a free Apple ID is valid for **7 days** (a paid developer account gives 365 days). After it expires the app cannot open until SideStore re-signs it. Re-signing uses the same Apple ID and **does not erase DSH Remote's local data**; sessions on the Host are unaffected too.

For each renewal:

1. Connect to Wi-Fi and open **LocalDevVPN**, then tap **Connect**.
2. Open **SideStore**; if asked, sign in with the same Apple ID used for the initial install.
3. In **My Apps**, tap **Refresh All** at the top, or tap the remaining-days counter on the DSH Remote row (for example `6 DAYS`) to refresh only that app.
4. Wait for the refresh to finish. The countdown resets and the app works again. If prompted to revoke or create a certificate, choose **Yes** / **Refresh Now**.
5. If DSH Remote is running while you refresh, swipe up to close it first and retry, so SideStore does not skip a running app.

Renew a day or two before the countdown reaches zero rather than waiting until the app has expired.

> SideStore expires too and appears in **My Apps**. **Refresh All** renews SideStore along with your apps. If SideStore has already expired and cannot open, reinstall SideStore from a computer with iloader (section 2.2), then refresh DSH Remote as above.

### Automatic renewal (optional)

SideStore can refresh apps in the background, but it has requirements and does not replace a quick manual check:

1. Open SideStore's **Settings** and find the **Refreshing Apps** section.
2. Turn on **Background Refresh** so SideStore attempts to refresh apps in the background while connected to Wi-Fi. You can also turn on **Disable Idle Timeout** to keep the device awake during an install or refresh.
3. Keep LocalDevVPN connected and stay on Wi-Fi during periods when you want background renewal to work.

iOS decides when background refresh runs, and SideStore's documentation requires LocalDevVPN for installs, updates, and refreshes. Treat automatic renewal as a convenience: open SideStore once a week (or whenever the remaining days are low) and tap **Refresh All** if needed.

## 4. Update to a new version

1. Download the new unsigned IPA from [Releases](https://github.com/flytutu-susu/ds-harness-remote/releases/latest).
2. With LocalDevVPN connected and Wi-Fi available, tap **+ → Choose from Files** in SideStore's **My Apps** and pick the new IPA.
3. **Do not delete the old DSH Remote first**: installing over it with the same Apple ID updates the app in place and keeps its data. Deleting the app clears its local data.
4. Open the new version and check that it connects to the Host.

Use the same Apple ID as the initial install for renewals and updates, so the signing identity does not change and the app can be installed over the old one.

## 5. Troubleshooting

| Symptom | What to do |
| --- | --- |
| After a few days the icon turns gray, the app cannot open, or iOS says it cannot verify the app | The free signature has expired. Connect LocalDevVPN and Wi-Fi, then refresh DSH Remote in SideStore → My Apps. If SideStore itself has expired too, reinstall SideStore from a computer first. |
| Install or refresh fails with an `AFC` connection error or no Wi-Fi/VPN connection | Confirm LocalDevVPN and Wi-Fi are connected, disable conflicting VPN or DNS-filter apps, retry, and restart SideStore and LocalDevVPN. If it still fails, replace the [pairing file](https://docs.sidestore.io/docs/advanced/pairing-file) with iloader. |
| Refreshing stops working after an iOS update or reset | The pairing file may have expired; replace it with iloader following the official [pairing file](https://docs.sidestore.io/docs/advanced/pairing-file) guide. |
| SideStore sign-in fails, installs hang, or an Anisette error appears | Change the Anisette URL in SideStore's Settings to an official server, and see SideStore's [FAQ](https://docs.sidestore.io/docs/faq) and [troubleshooting](https://docs.sidestore.io/docs/troubleshooting/common-issues). Avoid unknown, outdated Anisette servers; they can get an Apple ID locked. |
| An app-limit or App ID limit error appears | Free accounts can keep 3 self-signed apps (including SideStore) and create 10 new App IDs per 7 days. Delete unused self-signed apps or wait for the limit to reset; a paid developer account removes the 3-app limit and extends expiry to 365 days. |
| The app installs but Live Activity does not appear or the app will not launch | The signing tool must re-sign the `.appex` and embedded frameworks together with the app. Use SideStore or one of the established tools below; do not sign only the outer app. |
| "Untrusted Developer" appears on launch | Go to **Settings → General → VPN & Device Management** and trust the matching developer certificate. |

For more on accounts, installation, and error codes, see SideStore's [FAQ](https://docs.sidestore.io/docs/faq), [troubleshooting](https://docs.sidestore.io/docs/troubleshooting/common-issues), and [error codes](https://docs.sidestore.io/docs/troubleshooting/error-codes).

## 6. Other signing tools

SideStore is the recommended option here because it frees you from the computer after the first setup. Other tools can sign this unsigned IPA too; they mainly differ in how renewal works:

| Tool | First install | Later renewal | Notes |
| --- | --- | --- | --- |
| SideStore | Computer + iloader | Refresh on the phone with LocalDevVPN and Wi-Fi; background refresh available | The steps in this guide |
| [AltStore Classic](https://altstore.io) | Computer running AltServer | AltServer must be running on the same network; refresh from AltStore | Familiar to existing AltStore users, but still depends on a computer |
| [Sideloadly](https://sideloadly.io) | Computer + USB (Wi-Fi supported after pairing) | Sideloadly Daemon on the computer auto-refreshes when the device is reachable over Wi-Fi or USB; manual re-signing also works | Still depends on the computer; auto-refresh needs the daemon available |
| Xcode | macOS + build from source for a device | Reinstall through Xcode | Aimed at developers; see [iOS build and release](ios-build-and-release.md) |
| ESign, 爱思助手, and similar third-party tools | Depends on the tool | Depends on the tool | Verify where the certificate comes from and how data is handled; shared enterprise certificates or profiles from others are not recommended |

## 7. About the unsigned IPA and safety

- The unsigned IPA contains no signing certificate or provisioning profile, so it cannot be installed as-is. Signing is done entirely by you and your signing tool with **your own Apple ID**.
- The archive contains the main app, the Live Activity extension (`<bundleIdentifier>.attention`), and embedded frameworks; signing tools re-sign all of them. The project enables no entitlements that require a paid developer account, such as push notifications, so a personal free Apple ID can run it, including local Live Activities.
- This project does not collect or need your Apple ID or password. Only sign in inside trusted tools such as SideStore and iloader, and never share a verification code with anyone.
- Download the IPA only from this repository's Releases or Actions, and prefer signing with a personal Apple ID. Shared enterprise certificates can be revoked at any time and may carry privacy risks.

## Related links

- SideStore docs: [Prerequisites](https://docs.sidestore.io/docs/installation/prerequisites) · [Installation](https://docs.sidestore.io/docs/installation/install) · [FAQ](https://docs.sidestore.io/docs/faq) · [Troubleshooting](https://docs.sidestore.io/docs/troubleshooting/common-issues) · [Pairing file](https://docs.sidestore.io/docs/advanced/pairing-file)
- [iloader](https://iloader.app) · [LocalDevVPN (App Store)](https://apps.apple.com/app/localdevvpn/id6755608044)
- [DSH Remote Releases (unsigned IPA)](https://github.com/flytutu-susu/ds-harness-remote/releases/latest) · [Unsigned IPA workflow](https://github.com/flytutu-susu/ds-harness-remote/actions/workflows/ios-unsigned-ipa.yml)
- [iOS build and release](ios-build-and-release.md) · [Unsigned IPA notes](ios-build-and-release.md#unsigned-ipa-for-self-signing)
- [TestFlight beta (issue #20)](https://github.com/liguobao/ds-harness-remote/issues/20)
