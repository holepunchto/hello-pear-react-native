# hello-pear-react-native <a name="hello-pear-react-native"></a>

> Pear Hello World for React Native on mobile with `pear-mobile`

End-to-end boilerplate for embedding [pear-mobile][pear-mobile] into [React Native][react-native] apps and deploying peer-to-peer application updates.

- Peer-to-Peer Over-the-Air updates of the JavaScript bundle
- Embedded [Bare][bare] runtime worklets
- Application storage management
- Staged deployment pipeline with multisig production releases
- Native/OTA compatibility gating with `minver`

Built with [Expo][expo] SDK v55.

This is the mobile counterpart to [hello-pear-electron][hello-pear-electron]. The shared deployment flow lives in the [Pear docs][pear-deployments]. What differs on mobile:

- An OTA payload is a **JavaScript bundle per host**, not a set of native distributables — see [Build the OTA payload](#payload).
- Store releases and OTA payloads share **one SemVer sequence**, gated by `pear.json` `updates.minver` — see [Version management](#version-management).
- Native code tries an update on reload or launch and recovers from failed boots — see [OTA bundle loading](#ota-bundle-loading).

## MVP - EXPERIMENTAL

This boilerplate is MVP and Experimental.

## Table of Contents

- [Related Repositories](#related-repositories)
- [OS Support](#os-support)
- [Requirements](#requirements)
- [Terminology](#terminology)
- [Development](#development)
  - [Install](#install)
  - [Set an upgrade link](#set-a-development-upgrade-link)
  - [Bundle the worker](#bundle-the-worker)
  - [Run](#run)
- [Architecture](#architecture)
  - [Updates](#updates)
  - [Storage](#storage)
  - [Workers](#workers)
  - [OTA bundle loading](#ota-bundle-loading)
- [Version management](#version-management)
  - [JavaScript-only OTA release](#js-only-release)
  - [Native release](#native-release)
- [Peer-to-Peer Deployments](#deployments)
  - [Build the OTA payload](#payload)
  - [Release lines on mobile](#mobile-release-lines)
- [Store Submissions](#store-submissions)
- [CI](#ci)
- [Scripts](#scripts)
- [Troubleshooting](#troubleshooting)

## Related Repositories <a name="related-repositories"></a>

Pear has official templates for desktop, terminal, short-lived CLI, and mobile apps. See [Start from a template][from-a-template] to compare them and pick the one that matches what you're shipping.

## OS Support <a name="os-support"></a>

- iOS
- Android

## Requirements <a name="requirements"></a>

- `npm` via [Node.js][nodejs] — `node --version` >= 20.19.4 (enforced by React Native 0.83 [more info](https://docs.expo.dev/versions/latest/#each-expo-sdk-version-depends-on-a-react-native-version))
- [`pear`][pear-docs] — `npx pear`, required for the deployment flow

#### For iOS <a name="requirements-ios"></a>

- `xcodebuild -version` >= 26.2 — Expo SDK 55 builds against a current Xcode. React Native's own hard floor is 16.1 (below it the build raises `Please upgrade XCode`), but that is not sufficient for this SDK
- iOS version >= 15.1 — React Native's minimum deployment target

#### For Android <a name="requirements-android"></a>

- Android version >= 10 (API 29) — [react-native-bare-kit][react-native-bare-kit] sets `minSdk 29`, mirrored by `expo-build-properties` in `app.json`

[more info](https://docs.expo.dev/versions/latest/#support-for-android-and-ios-versions)

## Terminology <a name="terminology"></a>

The shared deployment terms are defined in the [release pipeline glossary][pear-release-glossary]. The mobile-specific ones:

- **OTA** - Over-the-Air. Data delivery without manual intervention
- **OTA Updates** - Direct software updates to running applications without manual reinstallation. On mobile an OTA replaces the **JavaScript bundle only**; native code ships through the App Store and Play Store
- **P2P** - Peer-to-Peer. Direct point-to-point communication between machines/devices without central servers
- **application drive** - the [Hyperdrive][hyperdrive] behind a Pear application
- **Deployment Directory** - the build directory that is staged; here it is `dist/`
- **worklet** - an embedded [Bare][bare] runtime instance hosted by the React Native app
- **minver** - `pear.json` `updates.minver`, the oldest **native** version an OTA payload is compatible with
- **native release** - a build distributed through the App Store or Play Store
- **multisig** - a co-signing protocol requiring a quorum of signers before writes can be committed. This cryptographically binds project integrity to collective sign-off
- **pear link** - a [link format][pear-link-format] for addressing peer-to-peer applications
- **quorum** - the minimum number of signers needed to commit a multisig write
- **release lines** - parallel deployment streams at different stability levels
- **seeding** - exposing a drive to peers for discovery and download
- **versioned link** - a pear link of the form `pear://<fork>.<length>.<key>` where fork, length and key correspond to [core.fork][hypercore-fork], [core.length][hypercore-length] and [core.key][hypercore-key] of the [Hypercore][hypercore] behind the [Hyperdrive][hyperdrive]

## Development <a name="development"></a>

Install dependencies and set a valid `upgrade` link before running the app.

### Install <a name="install"></a>

```sh
npm install
```

The native run scripts and `npm run prebuild` run `prepare` even if npm skips install scripts. It links the worker's native addons with [bare-link][bare-link] and bundles the worker. Rebuild the native app whenever those addons change.

### Set an upgrade link <a name="set-a-development-upgrade-link"></a>

The committed `upgrade` field may be the placeholder `pear://<YOUR_KEY_HERE>`. `pear-runtime-updater` parses the link **unconditionally in its constructor** — the `updates` flag is recorded but never gates the parse — so a placeholder throws `ERR_INVALID_URL` and kills the worklet at startup, even though this template disables updates in development. React Native never learns the worker died: the app renders its version and nothing else ever arrives.

`npm run ios` and `npm run android` therefore run `scripts/check-upgrade.js` before handing off to Expo — the mobile counterpart to the `readPackageJson` hook in hello-pear-electron's `forge.config.js`. It parses `package.json` `upgrade` with [pear-link][pear-link] and refuses to launch unless the result is a `pear://` link carrying a decodable drive key:

```
package.json#upgrade is not a valid link: pear://<YOUR_KEY_HERE> (Invalid URL)
Use `pear touch` to get a valid upgrade key for package.json#upgrade
```

Create a link and set it:

```sh
pear touch
```

```sh
npm pkg set upgrade=pear://qxenz5wmspmryjc13m9yzsqj1conqotn8fb4ocbufwtz9mtbqq5o
```

Committing a real development link is safe — the link only selects which drive the updater follows.

### Bundle the worker <a name="bundle-the-worker"></a>

```sh
npm run bundle:bare
```

Packs the worker for the BareKit runtime with [bare-pack][bare-pack], targeting iOS arm64, the iOS arm64 and x64 simulators, and Android arm64. The output, `src/worker.bundle.js`, is gitignored and is imported directly by `src/App.tsx`. The native run scripts, `npm run prebuild` and `npm run update` rebuild the worker automatically.

### Run <a name="run"></a>

```sh
npm run ios       # expo run:ios
npm run android   # expo run:android
```

Development builds always load JavaScript from Metro, so OTA bundle selection is never exercised. If the native version or plugin changed, run `npm run prebuild` before testing the release variants.

```sh
npm run ios:release
npm run android:release
```

## Architecture <a name="architecture"></a>

The application architecture is tightly scoped to handling P2P OTA updates, running an embedded [Bare][bare] worklet and facilitating [Peer-to-Peer Deployment](#deployments) flows.

Peer-to-peer logic runs in the worklet, which acts as the local backend for the React Native view.

### Updates <a name="updates"></a>

An update occurs when the seeded application drive is written to with a higher version.

When an update occurs, the instance will emit either the events updating and updated — or the event minver-required.

```js
pear.updater.on('updating', () => {
  // update view to indicate updating in progress
})
```

```js
pear.updater.on('updated', () => {
  // update view to indicate application updated
})
```

#### Disabling Updates <a name="disabling-updates"></a>

`src/App.tsx` passes `(!__DEV__).toString()` as the first worker argument. Development builds disable updates. Pass `'false'` to disable them in a release build too.

#### Applying <a name="ota-update-flow"></a>

The worker forwards `updating` and `updated` over `Bare.IPC`. When the user taps **Apply update**, the worker installs the bundle and replies with `pear:updateApplied` or `pear:updateFailed` and an error message. The app calls `reloadAppAsync()` only after a successful apply.

If the update needs a newer native release, the worker forwards `minver-required` and the app directs the user to the store. See [How `minver` is enforced](#minver).

### Storage <a name="storage"></a>

Storage is provided by `pear-mobile` inside the worklet. The default directory is the platform's persistent application-data directory, and `pear.storage` defaults to its `app-storage` child:

- iOS: the app's Application Support directory
- Android: the app's `files` directory

The worker and native loader must use the same `pear-runtime/` directory. The worker keeps its Corestore in `corestore/`, stages updates in `next/` and installs them in `ota/`. Native code tracks boot attempts in `boot.json` and keeps bundles in `boot-slots/`.

### Workers <a name="workers"></a>

`workers/main.js` contains the worker from [hello-pear-worker][hello-pear-worker]. This project's `package.json` maps `pear-runtime` to `pear-mobile` when bundling for iOS or Android.

The React Native side starts it with the static `PearRuntime.run()` from `pear-mobile` and gets back the worklet's IPC duplex:

```js
import PearRuntime from 'pear-mobile'
import bundle from './worker.bundle.js'

const IPC = PearRuntime.run('/worker.bundle', bundle, argv)
```

The other side of that stream is `Bare.IPC` inside the worker. The IPC duplex emits plain `Uint8Array` chunks rather than Buffers, so decode with `b4a.toString(data)` — `data.toString()` yields a comma-joined byte list.

`console.log` inside the worklet goes to the system log, not the Metro console: use `xcrun simctl spawn booted log stream` on iOS or `adb logcat` on Android.

### OTA bundle loading <a name="ota-bundle-loading"></a>

The project is already configured to load the OTA bundle when present. No manual native edits are required.

**app.json** – the [pear-runtime-react-native][pear-runtime-react-native] Expo config plugin is registered in `expo.plugins`:

```json
"plugins": [
  ["pear-runtime-react-native"],
  ...
]
```

**metro.config.js** – extends both the React Native and Expo defaults, which is what `npx react-native bundle` uses to produce OTA payloads.

```js
const { getDefaultConfig: getRNConfig, mergeConfig } = require('@react-native/metro-config')
const { getDefaultConfig: getExpoConfig } = require('expo/metro-config')

module.exports = mergeConfig(getRNConfig(__dirname), getExpoConfig(__dirname))
```

During prebuild the plugin patches `AppDelegate.swift` and `MainApplication.kt`. Debug builds use Metro. In release builds the native boot guard runs on launch and reload.

1. Native code tries an OTA with both `app.bundle` and `package.json` if its version is higher than the installed app and every previously tried OTA.
2. When the root component mounts, `src/App.tsx` calls `PearOtaBoot.confirm(version)` with the running bundle's own version before starting the worker. Keep this call in every OTA. If confirmation throws, the app asks the user to fully close and reopen it.
3. If the app exits before confirmation, iOS retries once on the next launch. Android allows one attempt with a UI. Reloading JavaScript in the same process does not consume another attempt.
4. Once attempts run out, the next launch uses the last confirmed OTA if it is newer than the installed app, otherwise the shipped bundle. The worker skips the failed version and older releases. Publish a higher version to deliver a fix.

The guard covers failures before confirmation. A crash after confirmation does not trigger fallback.

`ios/` and `android/` are gitignored and regenerated by `expo prebuild`, so a folder left over from an older plugin version keeps its old boot code — regenerate before concluding that an update problem is in JavaScript.

## Version management <a name="version-management"></a>

Native releases and OTA releases share one monotonically increasing [SemVer][semver] sequence. `package.json` `version` is the single source of truth and the only version that should be edited. It reaches three places:

- **The native build.** `app.config.js` exports `{ ...app.expo, version }`, so Expo writes it to iOS `CFBundleShortVersionString` and Android `versionName` during prebuild. A `version` set in `app.json` is ignored.
- **The OTA payload.** `npm run build` copies `package.json` into `dist/`. That copy's `version` is what the updater compares and what is stored beside the installed bundle.
- **The compatibility floor.** `pear.json` `updates.minver` is the oldest **native** version the payload runs on — not the payload's own version.

Comparison is full SemVer precedence including prerelease ordering (`1.0.0-alpha` < `1.0.0`) on both the Bare and the native side. Anything that is not valid SemVer counts as "not newer" and is never selected.

The ordering rules:

1. Every OTA version must be greater than the installed native version and every previously published OTA version.
2. Every new native release must be greater than every previously published OTA version, or an older OTA keeps overriding the newly installed native bundle.
3. Never reuse or decrease a published version.

Example: native `1.0.0` can receive OTA `1.0.1`, then OTA `1.1.0`. The next native release must be greater than `1.1.0` — choosing `2.0.0` with `minver` `2.0.0` stops older clients applying updates that need the new native runtime.

### How `minver` is enforced <a name="minver"></a>

`pear-runtime-updater` reads `updates.minver` from the same drive checkout as the payload. It compares that minimum with the **running JavaScript version** passed by `src/App.tsx`. This is why each native release must exceed every earlier OTA and set `minver` to the new native version.

If the running version is lower, the updater skips the payload and emits `minver-required` with `{ minver, version }`. `pear-mobile` forwards the event to the worker.

### JavaScript-only OTA release <a name="js-only-release"></a>

1. Bump `package.json` `version`.
2. Leave `pear.json` `updates.minver` unchanged.
3. `npm run update`, then stage and seed `dist/`.

### Native release <a name="native-release"></a>

For a release that changes native code, native dependencies, or the OTA/native contract:

1. Choose a `version` greater than every previous native and OTA release.
2. Set `pear.json` `updates.minver` to that same version.
3. `npm run prebuild`, then build and publish the native release — generated `ios/` and `android/` keep the old version until they are regenerated.
4. `npm run update`, then stage and seed.

Staging before the store release can direct users below `minver` to a store update that is still unavailable.

## Peer-to-Peer Deployments <a name="deployments"></a>

Use the [`pear`][pear-docs] CLI to deploy applications.

The shared release flow — stage, provision, and multisig — plus the Foundational Steps and release lines now live in the Pear docs:

- [Deploy your application][pear-deployments] — the Foundational Steps, command by command
- [Release pipeline][pear-release-pipeline] — how staging, provisioning, multisig, and release lines fit together

On mobile, **steps 3 and 4 become [Build the OTA payload](#payload)**: `npm run update` bundles the JavaScript and assembles `dist/`. Follow [Version management](#version-management) for the shared native/OTA version sequence, and [Store Submissions](#store-submissions) for native binaries. The remaining deployment steps use `dist` as the Deployment Directory.

The Foundational Steps bootstrap the deployment and then feed into the repeating release cycle:

```mermaid
graph TD
    subgraph Link Setup
        T(0. Touch & Seed) --> U(1. Set upgrade link)
    end

    U -.-> V

    V(2. Version) --> Make(3. Bundle JavaScript)
    Make --> Build(4. Build Deployment Directory)
    Build --> Stage(5. Stage)
    Stage -->|iterate| V
    Stage -->|stable| Prov(6. Provision)
    Prov -->|assessed| Req(7d. Prepare Request)
    Req --> Sign(7e. Sign)
    Sign --> Verify(7f. Verify)
    Verify --> Commit(7g. Commit)
    Commit --> Live[Production Live]
    Live -->|next release| V

    K(7a. Create Signing Keys) --> C(7b. Create Multisig Config)
    Prov -->|setup| C
    C --> L(7c. Set upgrade to Multisig Link)
    L --> Req
```

### Build the OTA payload <a name="payload"></a>

Checklist:

- `package.json` `version` bumped and `pear.json` `updates.minver` set for this release
- `package.json` `upgrade` set to the release line's link
- `package.json` `author`, `license`, `description`, `name` and `productName` set per brand
- `app.json` icons, `ios.bundleIdentifier` and `android.package` set per brand

```sh
npm run update
```

React Native bundles are architecture-agnostic within a platform, so the same iOS directory is supplied for the device and both simulator hosts:

```
dist/
  package.json
  pear.json
  by-arch/
    ios-arm64/app/HelloPear/app.bundle
    ios-arm64-simulator/app/HelloPear/app.bundle
    ios-x64-simulator/app/HelloPear/app.bundle
    android-arm64/app/HelloPear/app.bundle
```

The `build` script passes `--config ./pear.json` to `pear-build`, which copies it verbatim to `dist/pear.json` alongside `package.json`. This includes `updates.minver` and any [multisig config][pear-multisig-config]; editing the `multisig` block derives a different production key, editing `minver` does not.

> [!IMPORTANT]
> The `HelloPear` leaf is `package.json` `productName`, and it must match in three places: the `out/<platform>/HelloPear` paths in `bundle:react-native`, the directory basename passed to each `pear-build --<host>` flag, and the name the app passes into the worker. `pear-build` validates the app basename against the package identity, but the worker's name must still match: the updater looks for exactly `/by-arch/<host>/app/<productName>`.

`dist/` is then a Deployment Directory in the standard `package.json` + `by-arch/<host>/app` shape:

```sh
pear stage pear://qxenz5wmspmryjc13m9yzsqj1conqotn8fb4ocbufwtz9mtbqq5o dist
```

### Release lines on mobile <a name="mobile-release-lines"></a>

[Release lines][pear-release-lines] and [release line builds][pear-release-line-builds] work as on desktop, except that `upgrade` is compiled into the native build: a line is pinned to the build its users have installed, and no OTA can move them to another line.

| Release line | Native build its users run     | OTA source |
| ------------ | ------------------------------ | ---------- |
| development  | locally-built release variant  | stage link |
| staging      | internally distributed build   | stage link |
| rc           | TestFlight / internal testing  | stage link |
| prerelease   | TestFlight / internal testing  | provision  |
| production   | App Store / Play Store release | multisig   |

As on desktop the rc line's `upgrade` points at the production multisig link, so rc and prerelease builds receive no OTAs — each iteration is a new build. A line's `minver` must never exceed the native version its users run, or every payload on that line is skipped.

## Store Submissions <a name="store-submissions"></a>

This template carries no store configuration beyond `app.json` (`ios.bundleIdentifier`, `android.package`, icons and splash); signing, provisioning profiles and store metadata are project-specific, and no EAS or CI release workflow is set up here. Build from the generated `ios/` and `android/` projects with the usual platform tooling.

Store review can take days, and a payload staged during that window must not require the unreleased native build — see [Native release](#native-release).

## CI <a name="ci"></a>

`.github/workflows/ci.yaml` runs `npm run lint` on Ubuntu and `npm test` on a Bare base image for pushes to `main` and pull requests targeting `main`. It does not build the app, run prebuild, or exercise the worker bundle, and there are no unit tests.

`.github/workflows/publish.yml` publishes to npm on any `v*` tag — the tag shape `npm version` creates. This package is `private: true`, so such a tag produces a failing release job rather than a publish.

Signed native builds are not configured here; [hello-pear-electron: CI Configuration][electron-ci] covers the desktop equivalent.

## Scripts <a name="scripts"></a>

- `npm run prepare` - link the native addons and bundle the worker
- `npm run ios` / `npm run android` - run `prepare`, validate `package.json` `upgrade`, then `expo run:ios` / `expo run:android`
- `npm run ios:release` / `npm run android:release` - the same in release mode
- `npm run check:upgrade` - run the `upgrade` link check on its own ([pear-link][pear-link])
- `npm run prebuild` - run `prepare`, then regenerate `ios/` and `android/` with the Expo config plugin
- `npm run link` - run `link:ios` and `link:android` to link native worker addons before rebuilding the app
- `npm run link:ios` / `npm run link:android` - link addons into BareKit's platform-specific directories under `node_modules`
- `npm run bundle:bare` - pack the Bare worker into `src/worker.bundle.js` with [bare-pack][bare-pack]
- `npm run bundle:react-native` - write the iOS and Android JavaScript bundles to `out/`
- `npm run build` - npm normally runs the `prebuild` hook first, then [pear-build][pear-build] assembles `dist/`
- `npm run update` - bundle the worker and app, then assemble `dist/` without running Expo prebuild
- `npm run lint` - `lunte`; does not check formatting
- `npm run format` - `prettier . --write`; does not fix lint issues
- `npm test` - `prettier . --check && lunte`

## Troubleshooting <a name="troubleshooting"></a>

Deployment-side problems — lost write access, unexpected `pear stage` size increases, `INCOMPATIBLE_SOURCE_AND_TARGET` on commit, unreachable seeders — are covered in [Pear Docs: Troubleshoot desktop releases][pear-release-troubleshooting].

### The app shows its version and nothing else <a name="app-shows-version-only"></a>

The app shows its version while idle. If an expected update never appears, check the system log for a worklet startup failure. Builds made outside `npm run ios` / `npm run android` can skip the `upgrade` link check.

### The app did not update <a name="app-did-not-update"></a>

- Was `package.json` `version` bumped? An equal version is never selected.
- Is the `upgrade` link correct, and is the drive seeded?
- Was `npm run bundle:bare` re-run after the worker changed?
- Is this a debug build? Debug always loads from Metro.
- Was the app opened before the seeder came online? Peer lookups repeat roughly every 15 minutes — see [Seeder came online after the client][pear-seeded-after-open].
- Did the OTA fail before confirmation? Fully close and reopen the app to let the boot guard recover.

### The app says "Update available on the App Store / Play Store" <a name="minver-required"></a>

The payload's `minver` is higher than the running JavaScript version, so it was skipped by design — see [How `minver` is enforced](#minver).

### An update downloaded but the app still runs the old bundle <a name="old-bundle-still-running"></a>

Check that the native build includes the current plugin and the expected native version. In `pear-runtime/boot.json`, `tried` records the last attempt and `main` the last confirmed OTA. An empty `ota/` directory can be normal after a trial.

### The updater never sees a peer <a name="no-peers"></a>

`pear seed <link> --json` prints `firewalled` and `natType`; `natType: "Random"` is symmetric NAT, which defeats holepunching. Seed from a host with a public address or cone NAT.

## LICENSE

Apache-2.0

<!-- Reference Links -->

[pear-mobile]: https://github.com/holepunchto/pear-mobile
[hello-pear-worker]: https://github.com/holepunchto/hello-pear-worker
[hello-pear-electron]: https://github.com/holepunchto/hello-pear-electron
[bare]: https://github.com/holepunchto/bare
[nodejs]: https://nodejs.org
[pear-docs]: https://docs.pears.com
[from-a-template]: https://docs.pears.com/p2p/getting-started/from-a-template/
[hyperdrive]: https://github.com/holepunchto/hyperdrive
[hypercore]: https://github.com/holepunchto/hypercore
[hypercore-fork]: https://github.com/holepunchto/hypercore#corefork
[hypercore-length]: https://github.com/holepunchto/hypercore#corelength
[hypercore-key]: https://github.com/holepunchto/hypercore?tab=readme-ov-file#corekey
[pear-link-format]: https://github.com/holepunchto/pear-link?tab=readme-ov-file#pear-link-format
[pear-runtime-react-native]: https://github.com/holepunchto/pear-runtime-react-native
[pear-build]: https://github.com/holepunchto/pear-build
[pear-link]: https://github.com/holepunchto/pear-link
[bare-pack]: https://github.com/holepunchto/bare-pack
[bare-link]: https://github.com/holepunchto/bare-link
[react-native-bare-kit]: https://github.com/holepunchto/bare-kit
[expo]: https://docs.expo.dev
[react-native]: https://reactnative.dev
[semver]: https://semver.org
[pear-deployments]: https://docs.pears.com/how-to/operate-an-app/manual-deployment/deployment/
[pear-release-pipeline]: https://docs.pears.com/explanation/deployment-releasing-apps-p2p/
[pear-release-glossary]: https://docs.pears.com/explanation/deployment-releasing-apps-p2p/#glossary
[pear-multisig-config]: https://docs.pears.com/how-to/operate-an-app/multisig/set-up-multisig/#create-the-multisig-config
[pear-release-lines]: https://docs.pears.com/explanation/deployment-releasing-apps-p2p/#release-lines
[pear-release-line-builds]: https://docs.pears.com/how-to/operate-an-app/manual-deployment/deployment/#release-lines-and-multiple-stage-drives
[pear-release-troubleshooting]: https://docs.pears.com/how-to/operate-an-app/manual-deployment/troubleshoot-desktop-releases/
[pear-seeded-after-open]: https://docs.pears.com/how-to/operate-an-app/manual-deployment/troubleshoot-desktop-releases/#seeder-came-online-after-the-client
[electron-ci]: https://github.com/holepunchto/hello-pear-electron#ci-configuration
