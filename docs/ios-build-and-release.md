# iOS build and release

The iOS client is an Expo app at `apps/ios`. It shares all of its application
code with the Android client through `packages/app-core`; `apps/ios` holds the native modules, WidgetKit extension and
iOS build identity: `app.json`, `app.config.js`, config plugins, the Hermes
wrapper scripts and the entry point.

## Layout

| Path | Contents |
| --- | --- |
| `packages/app-core` | Shared source: `src/`, `App.tsx`, renderer build scripts, the test suite |
| `apps/android` | Android shell: entry point, `app.json`, Android config plugins, native modules |
| `apps/ios` | iOS shell: entry point, `app.json`, `app.config.js`, iOS config plugins, Hermes scripts |

The native `ios/` project **is committed** (see below for how to regenerate it),
because Xcode Cloud builds the workspace straight from the repository. `Pods/`,
`build/` and `.xcode.env.local` stay ignored. Regeneration is always
`pnpm --dir apps/ios run generate:ios` (pinned to `--no-clean`); a bare
`expo prebuild --platform ios` deletes `ci_scripts/` and resets the team and
version settings.

## Signing is Xcode Cloud's job; Actions only verifies and packages unsigned

GitHub Actions never signs and never uploads to Apple. Two jobs use no Apple
credential at all: the unsigned `ios-build` job proves the app compiles on every
relevant push, and `ios-unsigned-ipa` packs the same unsigned build into a
downloadable `.ipa` that each downloader re-signs with their own Apple ID. Xcode
Cloud — configured in App Store Connect against
`apps/ios/ios/DSHRemote.xcworkspace` — stays the only path that signs, archives
and distributes through TestFlight. Its bootstrap is
`apps/ios/ios/ci_scripts/ci_post_clone.sh`; see
[ios-xcode-cloud.md](ios-xcode-cloud.md).

No Apple credential is required by any workflow in this repository. The
repository-level `IOS_TEAM_ID` variable and `APP_STORE_CONNECT_*` secrets, if
configured, are inert: they would only be read by an Actions signing path if
one is ever reintroduced.

`EXPO_PUBLIC_*` values are inlined into the JavaScript bundle and are therefore
never secrets. `EXPO_PUBLIC_DSH_REMOTE_SERVER` overrides the default server for
a build; the in-app default stays user-editable.

Forks build without any configuration: both unsigned jobs disable code signing,
and `app.config.js` omits `appleTeamId` when `APPLE_TEAM_ID` is unset.

## Workflows

**`ci.yml` → `ios-build`** compiles the app unsigned on every pull request or
branch push that touches `apps/ios`, `packages/app-core`, the shared packages,
`patches/` or the lockfile. It needs no Apple credentials, so it runs for fork
pull requests and fork branches alike. It proves the app still builds; turning
that build into a distributable archive is `ios-unsigned-ipa.yml`'s job.

A `v*` tag does **not** run this workflow: a tag is the release signal consumed
by Xcode Cloud (signed archive and TestFlight) and, on the upstream repository,
by `release.yml`. Documentation-only changes skip CI entirely via
`paths-ignore`.

macOS runners bill at ten times the Linux rate, which is why the job stays
behind a path filter.

**`ios-unsigned-ipa.yml`** runs on manual dispatch and on `v*` tags. It rebuilds
the unsigned Release configuration, packs `Payload/DSHRemote.app` into
`dsh-remote-ios-<version>-<build>-unsigned.ipa`, and fails if that archive ever
carries a real code signature or a provisioning profile. A manual run uploads the
`ios-unsigned-ipa-<sha>` artifact (14 days); a tag run attaches
`dsh-remote-ios-<tag>-unsigned.ipa` to that tag's GitHub Release, next to the
Android APK and the unsigned HarmonyOS HAPs. See
[Unsigned IPA for self-signing](#unsigned-ipa-for-self-signing).

## Unsigned IPA for self-signing

`ios-unsigned-ipa.yml` is the distribution path for people who sign apps
themselves instead of using TestFlight. It needs no Apple credential, so it runs
from a fork as well as from the upstream repository.

For step-by-step SideStore installation, on-device renewal, and
troubleshooting, see the [iOS self-signing guide](ios-self-signing.md)
([简体中文](ios-self-signing.zh.md)).

- **How to get it.** Run the workflow from the Actions tab and download the
  `ios-unsigned-ipa-<sha>` artifact, or download
  `dsh-remote-ios-<tag>-unsigned.ipa` from the GitHub Release of a `v*` tag. A
  tag only publishes when it matches the version `packages/plugin/package.json`
  and `apps/ios/app.json` agree on, which is the coupling `release.yml` enforces
  on upstream.
- **What the archive is.** A zip whose `Payload/DSHRemote.app` is the unsigned
  Release build: neither the app nor its extension carries `_CodeSignature` or
  `embedded.mobileprovision`. The attention widget extension under `PlugIns/`
  and the embedded frameworks are inside, and every bundle has to be re-signed
  together. Packaging checks every bundle under `Payload/` and fails on a real
  signing identity; an ad-hoc signature that a prebuilt framework may ship with
  is tolerated, because re-signing replaces it.
- **Which project it builds.** Like `ios-build`, the job regenerates `apps/ios/ios`
  from `app.json` and the config plugins on a fresh checkout, so the archive
  reflects the declarative configuration and carries no `DEVELOPMENT_TEAM`.
  Xcode Cloud keeps archiving the committed project.
- **How to sign it.** Any iOS signing tool (Sideloadly, AltStore, ESign,
  爱思助手, …) applies a certificate and provisioning profile to the `.ipa`.
  Those tools re-sign the nested `.appex` and frameworks automatically; a tool
  that signs only the outer bundle produces a package iOS rejects at install or
  launch time. A free Apple ID's provisioning profile is short-lived (AltStore
  documents a one-week App ID lifetime) and the widget extension takes one of
  the account's App ID slots, so such installs are re-signed periodically.
- **Entitlements.** `apps/ios/ios/DSHRemote/DSHRemote.entitlements` is empty and
  local Live Activities need no push entitlement, so a personal Apple ID
  suffices to install and run the app. The widget's bundle identifier is
  `<bundleIdentifier>.attention` and must stay a child of the app's identifier.

It runs on a GitHub-hosted macOS runner, and that ten-times billing rate is why
it is manual or tag-driven rather than path-triggered.

## Version coupling

A release tag requires these to agree:

- `package.json`, `packages/plugin/package.json`, `packages/tui/package.json`
- `packages/app-core/package.json`
- `apps/android/package.json` and `apps/android/app.json` (`expo.version`)
- `apps/ios/package.json` and `apps/ios/app.json` (`expo.version`)

and these to match each other:

- `apps/android/app.json` → `expo.android.versionCode`
- `apps/ios/app.json` → `expo.ios.buildNumber`

`release.yml` enforces both, and additionally rejects an `expo.ios` section in
`apps/android/app.json` so the retired copy cannot drift back.

Xcode Cloud auto-increments the TestFlight build number, so
`expo.ios.buildNumber` acts as a floor rather than the shipped value.

`generate:ios` syncs `Info.plist` (`CFBundleShortVersionString` and
`CFBundleVersion`), but `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` in
`apps/ios/ios/DSHRemote.xcodeproj/project.pbxproj` must be updated manually in
both the Debug and Release configurations.

## Native configuration that must stay declarative

Regenerating `ios/` means anything hand-edited in Xcode is lost. These are the
non-obvious pieces and where they live:

- **Attention widget.** `plugins/with-attention-widget.js` embeds the WidgetKit
  extension. Device signing must cover both the app bundle identifier and its
  `.attention` extension. Local ActivityKit updates require no push entitlement.
- **Scene lifecycle.** `plugins/with-ios-scene-lifecycle.js` plus
  `plugins/ios-scene-lifecycle.swift` move React Native startup into
  `scene(_:willConnectTo:options:)`. Without it the app traps at launch on
  iOS 27 with *"UIScene life cycle is required for apps built with this SDK"*.
  The `UIApplicationSceneManifest` in `app.json` is the other half; the manifest
  alone yields a blank window. The plugin throws if the Expo template changes
  underneath it.
- **Background grace.** `plugins/with-background-connection-grace.js` adds a
  short `beginBackgroundTask` window so the WebSocket survives a brief
  backgrounding. Deliberately not a `UIBackgroundModes` declaration: iOS grants
  no indefinite background mode for WebSockets.
- **Hermes build phase.** `plugins/with-ios-build-diagnostics.js` marks the
  `hermes-engine` framework-replacement phase always-out-of-date, so switching
  Debug/Release cannot reuse the wrong binary.
- **Hermes global declarations.** `plugins/with-ios-hermes-globals.js` re-adds
  `HERMES_CLI_PATH` to the generated `.xcode.env`, pointing at
  `scripts/hermesc-with-globals.sh`. That wrapper passes
  `-include-globals=scripts/hermes-runtime-globals.js` so the bundler keeps
  undefined-variable diagnostics on while still declaring the globals React
  Native installs at runtime. Keep the wrapper executable.
- **Privacy manifest.** `expo.ios.privacyManifests` in `app.json` generates
  `PrivacyInfo.xcprivacy`. Prebuild writes that file only when the key is
  present.
- **Deployment target.** iOS 16.4, via `expo-build-properties`. If Xcode reports
  a mismatch against Expo modules, re-run `pod install` rather than raising it.
- **Plugin order matters.** `with-background-connection-grace` must come before
  `with-ios-scene-lifecycle`: the grace plugin inserts before an anchor the
  scene plugin's regenerated region would otherwise swallow.

## Dependency patches

`patches/` carries five pnpm patches applied by `pnpm install`. All five touch
only `ios/`, `apple/` or CocoaPods ruby scripts, so the Android build is
unaffected:

| Patch | Effect |
| --- | --- |
| `react-native-webview@13.16.1` | Fixes an always-zero data-detector mask that disabled every data-detector option. A behavior fix, not cosmetic |
| `react-native@0.86.2` | CocoaPods `rncore.rb` build warnings |
| `react-native-safe-area-context@5.7.0` | Fabric component-view warnings |
| `expo-localization@57.0.1` | iOS localization module warnings |
| `expo-modules-autolinking@57.0.10` | Project integrator warnings |

Re-verify them on any dependency upgrade. Never apply them by editing
`node_modules/` or `Pods/` directly.

## Building locally

```sh
pnpm install --frozen-lockfile
pnpm --filter './packages/**' -r build
pnpm --filter @ds-harness-remote/app-core run build:renderers
APPLE_TEAM_ID=857C9KMARL pnpm --dir apps/ios run generate:ios
(cd apps/ios/ios && pod install)
pnpm --dir apps/ios run ios          # or open apps/ios/ios/DSHRemote.xcworkspace
```

Set `APPLE_TEAM_ID` first for a device build; a simulator build does not need
it. Without `DSH_INTELLIGENT_UI_RENDERER_BUNDLE` the Intelligent UI renderer
falls back to a disabled stub: Release still compiles, but those cards do not
render.

## Checks

```sh
pnpm --filter @ds-harness-remote/app-core check   # renderers + data planes + tsc
pnpm --filter @ds-harness-remote/app-core test
pnpm --dir apps/ios check                  # tsc over the shell
```

## Xcode Cloud

The committed workspace includes the Xcode Cloud bootstrap for signed archives and TestFlight distribution. See the [workflow setup](ios-xcode-cloud.md).
