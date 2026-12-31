# Architecture notes (`src/`, `workers/`, bundling)

> Read before editing `src/`, `workers/` or `index.ts`, or when debugging worklet
> startup, IPC or bundling. Only non-obvious, code-verified facts — the code is the
> reference for everything else. Index: [AGENTS.md](../AGENTS.md).

The React Native view (`src/App.tsx`) talks to the Bare worklet (`workers/main.js`)
through `FramedStream` over BareKit IPC.

- React Native resolves `pear-mobile` to `react-native.js`. Its static
  `PearRuntime.run(filename, bundle, argv)` starts a worklet and returns its IPC.
  Bare resolves the same package to `bare.js`, which manages storage and updates.
  `pear-runtime-react-native` supplies the Expo plugin and native boot guard.
- **The `.bundle` extension in `'/worker.bundle'` is load-bearing, and it is Bare that
  requires it, not BareKit.** `Worklet.start()` only type-checks the filename and
  forwards it to the native `startBytes`/`startUTF8`; it never inspects the extension.
  The Bare runtime embedded in BareKit resolves `.bundle` as a Bare bundle rather than
  as plain JavaScript (BareKit's own default worklet name is `bare:/worklet.bundle`).
  The string is an identity, not a path on disk — the bytes come from the imported
  `src/worker.bundle.js`.
- **The IPC duplex emits plain `Uint8Array`, not Buffers** (`BareKitIPC._read` does
  `this.push(new Uint8Array(data))`). `data.toString()` on the React Native side yields
  a comma-joined byte list, not text — decode with `b4a.toString(data)`. In React
  Native, `b4a` resolves through its `"react-native"` export condition to
  `react-native.js`, which falls back to the pure-JS `browser.js` because
  `react-native-b4a` is not installed. `FramedStream` itself needs no mobile variant: it
  only depends on `streamx` and `b4a`, and the BareKit IPC object already is a `streamx`
  Duplex.
- `workers/main.js` is the inlined `hello-pear-worker`. This project's
  `package.json#imports` maps `pear-runtime` to `pear-mobile` for iOS, Android
  and simulators. `bare-pack` resolves that mapping at bundle time.
- `bare-pack` runs with `--linked` and four `--host` targets, so native addons resolve
  to `linked:` specifiers. `npm run link` uses `bare-link` to supply matching
  `.xcframework` and `.so` addons in
  `node_modules/react-native-bare-kit/ios/addons` and
  `node_modules/react-native-bare-kit/android/src/main/addons`.
- Reinstalling BareKit removes the generated addons. The native run scripts and
  `npm run prebuild` run `prepare` to link them and bundle the worker. Rebuild the
  native app after addon changes. A missing addon can break worklet startup even if bundling succeeds.
- Worklets are **suspended and resumed with the app**: `react-native-bare-kit` registers
  a global `AppState` listener that calls `suspend()` on `background` and `resume()` on
  `active` for every live worklet. Backgrounded P2P work stops; do not assume the swarm
  keeps replicating while the app is not foregrounded.
- **Nothing terminates the worklet.** `App.tsx`'s effect cleanup destroys the pipe but
  never calls `worklet.terminate()`, and the effect holds no reference to the worklet —
  `PearRuntime.run()` returns only the IPC. Every effect re-run (Fast Refresh, a remount)
  starts another worklet against the same storage directory, so two Corestores contend
  for the same files. Restart the app rather than trusting a hot reload when debugging
  worker behavior.
- The worker sends `updater-error <message>` on updater errors and
  `unknown-message <frame>` for unrecognized commands. The UI ignores those frames,
  `Hello from worker` and `update-scheduled <delay>`. Apply failures use a separate
  `pear:updateFailed <message>` frame that the UI displays.
- `console.log` inside the worklet does not reach the Metro console — BareKit writes it
  to the system log (`bare` identifier): `xcrun simctl spawn booted log stream` on iOS,
  `adb logcat` on Android. A worker that dies at boot therefore looks like a UI that
  simply never updates.
- **A stall is usually the network, not the code, and the two look identical.** An
  update that never arrives most often means the machine seeding it is unreachable:
  `pear seed <link> --json` prints `firewalled` and `natType`, and `natType: "Random"`
  is symmetric NAT, which defeats holepunching. Mobile networks make this more likely,
  not less. Before debugging app logic, confirm replication works at all.
