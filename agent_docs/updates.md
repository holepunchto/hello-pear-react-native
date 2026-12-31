# OTA update behavior

> Read before touching the update flow or update UI, `pear.json`, versioning, or when
> debugging an update that never arrives or never takes effect. Only non-obvious,
> code-verified facts — the code is the reference for everything else. Index:
> [AGENTS.md](../AGENTS.md).

The worker replicates the update drive and stages the payload under
`pear-runtime/next/`. Tapping **Apply update** installs it under `pear-runtime/ota/`.
Native code chooses what runs on the next reload or launch.

## Timing

- Immediate check when the updater opens; after a drive `append`, a check on a
  randomized delay drawn once per process (`opts.delay`, default ≤ 1 h). Appends within
  60 s of boot check immediately; each new append cancels and reschedules the pending
  check. Checks are debounced. Pass `delay: 0` for tests.
- Only a strictly-newer SemVer wins — `current.compare(remote) >= 0` returns early.
  **No downgrade path**; a rollback must be re-staged under a higher version.
- When the drive version equals the running version, the updater can prefetch the
  payload once to speed up a later update.

## Compatibility

`pear-runtime-updater` reads lowercase `updates.minver` from `/pear.json` on the
same checkout as the payload. The worker passes the **running JavaScript version**,
which can exceed the installed native version. Each native release must exceed
every earlier OTA and set `minver` to its own version. Leave it unchanged for
JavaScript-only releases.

Below the minimum, the updater skips the payload. `pear-mobile` forwards
`minver-required` to `workers/main.js`, which sends the matching frame to
`App.tsx` to show the store prompt.

## Apply

- `pear-build` puts `package.json` at the drive root. The mobile install must pair
  that checkout's manifest with `app.bundle` before swapping the staged directory
  into `ota/`. Native boot requires both files.
- The worker replies with `pear:updateApplied` on success. The app then calls
  `reloadAppAsync()`. If applying throws, the worker sends
  `pear:updateFailed <message>` and the UI shows the error without reloading.

## Native boot selection

- Expo prebuild patches `AppDelegate.swift` and `MainApplication.kt` with the
  `OTA v5` marker. Android's generated `modules/pear-runtime-reload/` hook repeats
  selection on reload. Use a release build for tests. Debug builds use Metro.
- Native code uses `pear-runtime/` under Application Support on iOS or
  `context.filesDir` on Android. The worker must use the same location.
- A new OTA must outrank the installed app, last confirmed version (`main`) and
  last attempted version (`tried`) under SemVer. Native code records the trial
  in `boot.json` before running JavaScript and keeps the bundle in
  `boot-slots/<version>/`. An empty `ota/` after startup is normal.
- Keep `PearOtaBoot.confirm(version)` in the root mount effect before worker
  startup. Confirmation makes this version the fallback. If it throws, prompt
  a full restart. A same-process reload can select the same trial again.
- If the app exits before confirmation, iOS retries once. Android allows one
  attempt with a UI. Once attempts run out, the next launch uses the last confirmed
  OTA if newer than the installed app, otherwise the shipped bundle. After fallback,
  `pear-mobile` skips versions at or below `tried`. Publish a higher version to recover.

## Seeding / replication

- The app joins the drive **client-only** and never seeds — run dedicated `pear seed`ers.
- `store.replicate` is registered **only when updates are enabled**, so app data in the
  worker's corestore will not replicate in development (where `__DEV__` sends
  `'false'`). When adding app P2P storage, hoist the
  `swarm.on('connection', (c) => store.replicate(c))` line out of the updates-gated
  block and join your app topic separately; only the updater-drive join stays gated.
